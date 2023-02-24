## Adding and removing drivers.

### Adding a driver:

> [`.add()`] returns the [Driver] object which can be used, for example, to assign driver's username in your database.

```ts
const driver = await tracksim.drivers.add("DRIVER-STEAM-ID-HERE");
console.log(driver.username);
```

### Removing a driver:

> [`.remove()`] returns `200` when succeed.

```ts
const result = await tracksim.drivers.remove("DRIVER-STEAM-ID-HERE");
console.log(result);
```


[`.add()`]: ../blob/master/src/lib/DriverManager.ts#L20
[`.remove()`]: ../blob/master/src/lib/DriverManager.ts#L40
[Driver]: https://docs.tracksim.app/docs/api/endpoints#response-1