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
If you choose to use the randomization options we have provided, navigate over to `Qgen_customization.py`. Then, follow the provided steps to set up your question. These instructions are also detailed within the file itself in the comments, if you'd prefer to look there.

  1. **Modify the codestring** either by changing the string in `code_string` or by providing a file name in `code_filepath` the codestring should be read from. 
     1. The program will always override `code_string` with `code_filepath` if the latter is provided, so remember to set it to `None` if you do not want it to be used. 
     2. Consider making variable names such as "a", "b", etc. if you are randomizing so replacement will be clearer. 
  2. **Set up variable name replacements** in `allowed_names` with 
     1. The original name should be the key
     2. The value should be a list of the replacement names as strings and/or functions that can be used to generate replacement names
  3. ** Set up value assignment replacements** (for expressions coming after "=" where a variable is being assigned) in `allowed_assignment_values` 
     1. The key should be the line number of the expression that needs to be replaced
     2. The value should be the new expression coming after "="
  4. If more in-depth replacements have to happen, such as replacing an `append` statement with an `extend` half of the time, replace the part of the code that needs to be replaced with a string that will never occur in any other part of the code, such as `$$$1$$$` like so `lst.append(x)` --> `lst.$$$1$$$`. Then in `special_replacements`:
     1. Use as the key the string you used, in our example we used `$$$1$$$`
     2. Use as the value a list of potential replacements. For our example, `['append(x)', 'extend([x])']` might be a good option
     3. Keep in mind that special replacements are done first in execution, so if you wanted `x` in our example to have a randomized name from `allowed_names` that replacement would still occur.

## Testing Our Question Generation
Before testing in PrairieLearn, you should run `Qgen_customization.py` a few times to make sure the code can be generated without errors, and  looks correct. Once that's done, you can load the question into PrairieLearn and generate a few variants to ensure the generation and solution generation works correctly in PrairieLearn. If the generated code causes errors when run, PrairieLearn will err during generation. 
