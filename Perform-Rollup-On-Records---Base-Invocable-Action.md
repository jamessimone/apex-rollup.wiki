# Perform rollup on records Invocable

This Invocable Action is referred to as the "base" action because it comes from `Rollup.cls`, the entry point for all things `apex-rollup`. It works best when called from a Record-Triggered Flow, where you have access to the `$Record` and `$Record_Prior` variables:

![Setting up a Record-Triggered Flow](https://github.com/jamessimone/apex-rollup-images/blob/main/media/configure-rt-flow.PNG)

To properly pass your input variables to the flow, create two Collection variables (you can call them whatever you'd like; I tend to go with `Records` and `OldRecords`):

![Create flow collection variables](https://github.com/jamessimone/apex-rollup-images/blob/main/media/create-flow-collection-variables.PNG)

- the easiest way to do this is to start in an Assignment element and click the box under the "Variable" section
- click "New Resource"
  - Resource Type: Variable
  - API Name: again, I usually go with "Records" and "OldRecords"
  - Description: optional
  - Data Type: Record (be sure to check off the "Allow multiple values" checkbox)
  - Object: select the same object that your Record-Triggered flow starts from
  - Availability Outside The Flow: make sure to check off "Available for Input"
- select your newly created resource and change the Operator value to "Add"
- use `$Record` as the value for your "Records" collection, and `$Record_Prior` for the "OldRecords" collection:

Here's what your Assignment element should look like once all that jazz is done:

![Assign to collection variables](https://github.com/jamessimone/apex-rollup-images/blob/main/media/assign-to-collection-variables.PNG)

*Work in progress* - check back here for more!
