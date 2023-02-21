First things first, you need an API key. More info on how to obtain one can be found on the official [TrackSim Documentation](https://docs.tracksim.app/docs/api/authentication#how-to-get-an-api-key).

After you got the key you can pass it to the TrackSim class constructor options:

```ts
// TS
import TrackSim from "tracksim.js";
// or CommonJS
const TrackSim = require("tracksim.js");

// Pass the key as a string
const tracksim = new TrackSim("API-KEY-HERE");
```

Voila! Now that you have initialized a new TrackSim class, you can do everything else... As long as the key is correct :D

You can check if it's correct by calling [`.company()`](../blob/master/src/lib/TrackSim.ts#L38), that will give you some details about your VTC.

```ts
const company = await tracksim.company();
console.log(company);
```