# How to Generate Your Codestring
## Populate with Generated Codestring
In order to populate the question with a generated codestring as opposed to a static, typed codestring, make sure `pl-code` is configured as shown below
`<pl-code language="python">
{{params.codestring}}
</pl-code>`

## Replacing Randomization Options with your Own 
If you don't like our randomization options and want to work with your own, you can replace the code generation function with your own in `server.py`. Simply replace the value assigned to `data["params"]["codestring"]` like so:

`data["params"]["codestring"] = yourNewQuestionGenerator(data['variant_seed'])`

_Note: If you do end up using your own generator, we recommend taking_ `data['variant_seed']` _into your custom function as a variable to use as a randomizer seed for easier debugging. This allows you to see the seed problems were generated with in PrairieLearn, which can be useful if you want to reproduce a student's problem or if you need to reproduce a bug._

## Using Our Randomization Options
If you choose to use the randomization options we have provided, navigate over to `Qgen_customization.py`