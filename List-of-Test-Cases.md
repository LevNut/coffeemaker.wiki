| ID | Name | Description |
| --- | --- | --- |
| TC1 | testAddRecipe() | Checking if the coffeemaker can add the 4th recipe. |
| TC2 | testAddSameRecipe() | Testing if the coffeemaker can add the same recipe or not. |
| TC3 | testDeleteRecipe() | Testing if the coffeemaker can delete the recipe. |
| TC4 | testDeleteNonExistedRecipe() | Checking if the deleted recipe is null. |
| TC5 | testEditRecipe() | Checking that the edited values is correct. |
| TC6 | testEditNonExistedRecipe() | Testing if the coffeemaker can edit non-existed recipe. |
| TC7 | testAddInventory() | Test adding the default ingredient in inventory. |
| TC8 | testAddInventoryByNegativeCoffeeInteger() | Comparing if the selected amount ingredient, the coffee, output is able to add correctly to the inventory. |
| TC9 | testAddInventoryByNegativeMilkInteger() | Comparing if the selected amount ingredient, the milk, output is able to add correctly to the inventory. |
| TC10 | testAddInventoryByNegativeSugarInteger() | Comparing if the selected amount ingredient, the sugar, output is able to add correctly to the inventory. |
| TC11 | testAddInventoryByNegativeChocolateInteger() | Comparing if the selected amount ingredient, the chocolate, output is able to add correctly to the inventory. |
| TC12 | testAddInventoryCoffeeByString() | Comparing if the invalid ingredient output of coffee is able to add correctly to the inventory. |
| TC13 | testAddInventoryMilkByString() | Comparing if the invalid ingredient output of milk is able to add correctly to the inventory. |
| TC14 | testAddInventorySugarByString() | Comparing if the invalid ingredient output of sugar is able to add correctly to the inventory. |
| TC15 | testAddInventoryChocolateByString() | Comparing if the invalid ingredient output of chocolate is able to add correctly to the inventory. |
| TC16 | testMakeCoffee() | Testing if the coffee is successfully made with the given recipe.  |
| TC17 | testMakeCoffeeByNegativeInteger() | Testing whether the coffee is successfully made if the amount of money is negative. |
| TC18 | testMakeCoffeeWithoutRightAmountOfMoney() | Testing whether the coffee is successfully made with the given recipe without the proper amount of money. |
| TC19 | testMakeCoffeeWithoutIngredients() | Testing whether the coffee is successfully made without using enough ingredients. |
| TC20 | testMakeCoffeeWithoutRecipe() | Testing whether the coffee is successfully made without using any recipe. |
| TC21 | testCheckIngredient() | Testing if the spent amount of ingredient is correctly shown in the inventory or not. |
| TC22 | testMockMakeCoffeeGetRecipes() | Testing if the method makeCoffee() calls getRecipes() and calls addRecipe() or not |