In Lux we use a functional programming technique called Optics which creates copies of an immutable data structure whenever we modify one of its property. Let's consider an example:


```kotlin
data class OpticExample(val house: House) {
    companion object {
        val house: Lens<OpticExample, House> = lensOf(
            get = OpticExample::house,
            set = { copy(house = it) }
        )
    }
}

data class House(val address: Address) {
    companion object {
        val address: Lens<House, Address> = lensOf(House::address, { copy(address = it) })
    }
}

data class Address(val street: String, val number: Int) {
    companion object {
        val number: Lens<Address, Int> = lensOf(Address::number, { copy(number = it) })
    }
}
``` 

If we want to create a new state with an updated house number, we need to use the `copy()` function a lot of times. 

```kotlin
fun setNumber(state: OpticExample, number: Int): OpticExample =
    state.copy(
        house = state.house.copy(
            address = state.house.address.copy(
                number = number
            )
        )
    )
```

It is great that Kotlin creates such utility for us, but the nesting makes it hard to read and to maintain. Especially when our application's state is growing. How about updating a value that is 6 level deeps? With optics you can eliminate by caching a path to a property. That path holds functions to get, set or modify that property.

```kotlin
private fun setNumberByOptics(state: OpticExample, number: Int): OpticExample =
    OpticExample.house
        .compose(House.address)
        .compose(Address.number)
        .set(state, number) // or `get` or `modify`
```

To keep it simple we only look to a path that reaches a property, but Optics allow us to reach a certain case of a `sealed class` (update user name ONLY when he is signed in for instance) or target a specific element in a `Set`, `List` or `Map`. To learn more of this, you can visit the website of [Arrow KT](https://arrow-kt.io/learn/immutable-data/intro/).

This makes it easier to maintain updates to the state, but it require us to always pass along the source (`OpticExample`) to all of our updating functions. To solve the issue, Lux includes a wrapper that pre-applies getting and setting the source through a `Mutable`. This mutable a simple object holding a `get` and a `set` function, which can be provided by Kotlin's `MutableStateFlow` or Swift's `CurrentValueSubject`. 

```kotlin
private fun example(flow: MutableStateFlow<OpticExample>) {
    val mutable: Mutable<OpticExample> = flow.toMutable()
    val focus: FocusedLens<OpticExample, OpticExample> = mutable.lens

    setNumberByFocus(focus, 42)
}

fun setNumberByFocus(state: FocusedLens<*, OpticExample>, number: Int) {
    state
        .compose(OpticExample.house)
        .compose(House.address)
        .compose(Address.number)
        .set(number)
}
```