In order to manage the numerous inner variables of the BumpHunter class, a few methods are proposed.  
These methods allow for example to export/import the parameters and results of the last scan method using a python dict format.

[More about BumpHunter inner variables](https://github.com/lovaslin/pyBumpHunter/wiki/Inner-variables)

## `SaveState`

This method save all the parameters and results currently stored in a BumpHunter instance into a python dict.  
Each inner variable has a dedicated key entry in this python dict.

Returns: 
* `state` :  
    The python dict containing all the parameter and results stored in a BumpHunter instance.  
    The keys are identical to their corresponding inner variable names.

## `ImportState`

Method that import all the parameters and results of a previous BumpHunter instance in a new one.  
This method can use the `state` dict returned by the `SaveState` method to perform this operation.

Arguments:
* `state` :  
    Python dict that follow the same specification than the one returned by the SaveState` method.
    All the inner variables of this BumpHunter instance are overwritten by their corresponding dict entries.
    **Note:** If a entry is missing, its corresponding inner variable will be set to its default value.

## `Reset`

Method used to reset all the results stored in a BUmpHunter instance.  
**Use with caution !**  
It is advised to save the results with the `SaveState` method before you erase them (unless you don't mind loosing them).