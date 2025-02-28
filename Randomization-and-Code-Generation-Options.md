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
If you choose to use the randomization options we have provided, navigate over to `Qgen_customization.py`. Then, follow the provided steps to set up your question.

  1. **Modify the codestring** either by changing the string in `code_string` or by providing a file name in `code_filepath` the codestring should be read from. 
    1. The program will always override `code_string` with `code_filepath` if the latter is provided, so remember to set it to `None` if you do not want it to be used. 
    2. Consider making variable names such as "a", "b", etc. if you are randomizing so replacement will be clearer. 
  2. Set up variable name replacements in `allowed_names`