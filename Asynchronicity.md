Changing state is trivial and will not bring you an application. Most of our work nowadays is downloading and presenting data, which involves asynchronicity!


- **exhausting**: Allows only one concurrent operation at a time, queuing the next ones.
- **switching**: Allows only one concurrent operation at a time, cancelling current when a next one arrives.
- **merging**: Allows multiple concurrent oparations at a time, but does not guaranteer order if output matches the order of input.
- **concatting**: Allows multiple concurrent oparations at a time and guarantee the order of output matches the order of input.

This all makes more sense with a use case. Say you develop a sign in functionality with a username input, password input and a sign in button. When the user press the sign in button, it should login, But when the user press the sign in button twice... What should happen? Usually switching is the right behavior. It cancels the running sign in and starts a new one.

Another example; say you build feed-like list with pagination. Loading more can not happen when it is already loading, so `Behavior.exhausting` is your friend. 

# Async
An `Async` is a representation of the 4 states asynchronous work can be int: `idle`, `executing`, `success` or `failure`. 

Let's look at a real world example of a login functionality.

```kotlin
data class Credentials(val name: String, val pass: String)

@JvmInline value class Token(val value: String?)

data class State(val isSigningIn: Async<Credentials, Token> = Async.Idle())
```

Within our state we define `Async` with `Credentials` of the input for each asynchronous work and `Token` as the result. Give it a default value the represents it being idle. Next we need to create actions that can trigger the asynchronous work.

```kotlin
class AwesomeApi {
   suspend fun signIn(credentials: Credentials): Token {
       delay(2000)
       return Token("MyPrettyToken")
   }
}

class Actions(scope: CoroutineScope, api: AwesomeApi, focus: FocusedLens<State, State>) {
    private val signInActions = focus
        .compose(lensOf(State::isSigningIn, { copy(isSigningIn = it) })) // 1
        .toAsyncActions(
            scope, // 2
            Behavior.switching(suspension = { api.signIn(it) }) // 3
        )

    fun signIn(name: String, pass: String) = // 4
        signInActions.start(Credentials(name, pass)) 
}
```

1. Just composing to the desired property. This will return a `FocusedLens<*, Async<Credentials, Token>>`. There is an extension function that converts this into an interface with the methods necessary to control asynchronous work. See `Action` for reference.
2. Apply a `Coroutinescope` on which the asynchronous work is started on and where it receives its result. Note this is NOT the thread where asynchronous work is being done!
3. The behavior the asynchronous work is executed in. Note the `suspension =` is used for wrapping a `suspend fun`. There is also `flow =` for wrapping `Flow<T>` operations, but more on those later. 
3. Expose a simple action to be used in the app/UI side.  This will call the `Async.start` function and any subsequent calls will cancel running work, if anything was running. 

NOTE that we created the `signInActions` property to cache the returned `Actions`. It is very important that you do so. Internally it uses an active `Channel`, which needs to be disposed of before abandoning the property. Use `Actions.cancel` or cancel the owning `CoroutineScope`.

For completeness sake; lets run a test that proves above code is actually working.

```kotlin
@Test
fun signInTest() = runTest {
    val job = Job()
    val machine = Machine(
        value = State(),
        actionsFactory = { scope, focus -> Actions(scope, AwesomeApi(), focus) },
        scope = this + job
    )
    val result = mutableListOf<Async<Credentials, Token>>()

    launch(job) {
        machine.map { it.isSigningIn }.toList(result)
    }

    machine.actions.signIn("namey", "passey")
    advanceUntilIdle() // wait for signIn and all emissions of the `Flow` 
    job.cancel() // cancel the Action mechanism and the gathering of `result`

    assertEquals(result.size, 3)
    assertTrue(result[0] is Async.Idle)
    assertTrue(result[1] is Async.Executing)
    assertTrue(result[2] is Async.Success)
}    
```

# Stream
The `Async` is useful for a suspension function, or in other words: something that emits exactly 1 value over time. Yet with Coroutines it is possible to emit multiple values over time with the use of `Flow<T>`. For this case Lux contains a helper called `Stream`, which is essentially a placeholder for an `Async<T, Unit>` for representing the state of the flow and the result of the last emissions of the flow.

```kotlin 
private fun `what is a stream`(stream: Stream<String, Int>) {
    val state: Async<String, Unit> = stream.state
    val result: Int? = stream.result
}
```

Very similar to managing an `Async`, we just need compose our state to property of `Stream` and call `toStreamActions`. There we can specify the behavior, but instead of applying a suspend function, we give it a function that returns a `Flow`.

```kotlin
data class State(val clock: Stream<Unit, Int>)

class Actions(val scope: CoroutineScope, val focus: FocusedLens<*, State>) {
    private val actions = focus
        .compose(lensOf(State::clock, { copy(clock = it) }))
        .toStreamActions(
            scope,
            Behavior.switching(flow = { 1.until(Int.MAX_VALUE).asFlow().onEach { delay(1000) } })
        )

    fun start() = actions.start(Unit)
    fun stop() = actions.stop()
}
```

Notice that main difference between `Behavior.switching(flow = ...)` `Behavior.switching(suspension = ...)` is the parameter name? It is possible to give a Stream a suspend function as well it is possible to `Async` a Flow. It is not typical, but there are cases this can be desirable. 

If these actions would `start()` it will change the `Stream.state` to `Executing` and after a second the `Stream.result` would become 0 and each other second the result would increment.

# Side effects

In the example below we want to call the news as soon we catched a name-worthy fish. As soon the state changed from `Executing` to `Success`, we send the worthy name to the `callTheNews`.

```kotlin
object Bait

@JvmInline
value class Fish(val name: String?)

data class State(val catchingFish: Async<Bait, Fish> = Async.Idle())

class Actions(scope: CoroutineScope, val focus: FocusedLens<*, State>, val callTheNews: (name: String) -> Unit) {
    private val actions = focus
        .compose(lensOf(State::catchingFish, { copy(catchingFish = it) }))
        .toAsyncActions(
            scope,
            Behavior.switching(suspension = {
                when (Random.nextBoolean()) {
                    true -> Fish("Nemo")
                    false -> Fish(null)
                }
            }),
            effect = { flow ->
                flow
                    .record() // Creates a pair of the last two emissions
                    .onEach { (previous, next) ->
                        if (previous is Async.Executing && next is Async.Success)
                            next.result.name?.let(callTheNews)
                    }
            }
        )

    fun catch() = actions.start(Bait)
}
```
