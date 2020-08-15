# BetterBallsAPI
BetterBallsAPI can be used to make some checks easily.
## `com.alonsoaliaga.betterballs.api.BetterBallsAPI`
### Available methods
### `ItemStack createBall()`
+ Returns a new ball (with random texture if option enabled).
### `ItemStack createBall(String texture)`
+ Returns a new ball with the texture specified.
### `@Nullable` `ItemStack revivePet(ItemStack itemStack)`
+ Returns the ball with the pet revived. Returns null if item is null, item not a ball, pet is in the ball or pet is alive.
### `boolean isBall(ItemStack itemStack)`
+ Returns if the item is a ball. Returns false if item is null.
