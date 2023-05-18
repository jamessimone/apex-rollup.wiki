# Welcome to the Apex Rollup wiki!

When using `apex-rollup`, there's a lot of information in the [Readme](../blob/main/README.md) to go through. To that end, I'm starting to flesh out in more detail (and with more images) the three primary ways to interact with `Rollup` in an org on YouTube:

## YouTube Video Tutorials

- [Setup & Full Recalc Walkthrough](https://youtu.be/QBb0r530ZV4)
- [Record Triggered Flow Setup](https://youtu.be/jZy4gUKjw3Q)
- [Apex Setup with one line of code!](https://youtu.be/RyQHXi5boW0)
- [Rollup Control custom metadata configuration](https://youtu.be/vUP_uBB2m-k)
- [Unit testing Apex Rollup](https://lnkd.in/gGSNGXyh)

## Wiki Articles

Take a look at using Apex Rollup:

- through Invocable Actions
  - by using the [`Perform rollup on records` "base" action](./Perform-Rollup-On-Records---Base-Invocable-Action)
  - by using the [`Perform Rollup__mdt-based rollup` action](./Perform-Rollup__mdt-based-rollup-Invocable)
  - by using the [`Process Deferred Rollups` action](./Process-Deferred-Rollups-Action) (the "base" action is only deferred when you opt into deferral as an optional argument on the Invocable Action; the `Rollup__mdt`-based action is deferred by default)
- through Apex
- through Flexipages
  - through the `Recalculate Rollup` tab and application
  - through a parent-level record by adding the `Recalc Rollups Button` custom component to a record flexipage

---

By _far_ the most common issue I hear people having when setting `apex-rollup` up is forgetting to enable the `Rollup Settings` Org Wide Default. Don't forget this step!

---

Developers, make sure to check out the [Rollup Architecture](./Rollup-Architecture) section to see how `apex-rollup` works under the hood.
