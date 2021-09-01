## Requirements
**1. Add a Recipe**

> **Description** : Only three recipes may be added to the CoffeeMaker. A recipe consists of a name, price,
units of coffee, units of milk, units of sugar, and units of chocolate. Each recipe name must
be unique in the recipe list. Price must be handled as an integer.

**2. Delete a Recipe**

> **Description** : A recipe may be deleted from the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker.

**3. Edit a Recipe** 

> **Description** : A recipe may be edited in the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker. After selecting a recipe to edit, the user will then enter the new recipe information. A recipe name may not be changed.

**4. Add Inventory**

> **Description** : Inventory may be added to the machine at any time from the main menu, and is added to
the current inventory in the CoffeeMaker. The types of inventory in the CoffeeMaker are
coffee, milk, sugar, and chocolate. The inventory is measured in integer units. Inventory
may only be removed from the CoffeeMaker by purchasing a beverage

**5. Check Inventory**

> **Description** : Inventory may be checked at any time from the main menu. The units of each item in the
inventory are displayed.

**6. Purchase Beverage**

> **Description** : The user selects a beverage and inserts an amount of money. The money must be an
integer. If the beverage is in the RecipeBook and the user paid enough money the
beverage will be dispensed and any change will be returned. The user will not be able to
purchase a beverage if they do not deposit enough money into the CoffeeMaker. A user's
money will be returned if there is not enough inventory to make the beverage.


## Status Chart

|Requirements | Test case ID | Status |
|-------------|--------------|--------| 
| Add a Recipe | TC19 - TC21 | TC19: Passed, TC20: **Failed**, TC21: Passed |
| Delete a Recipe | TC22 - TC23 | TC22: Passed, TC23: Passed |
| Edit a Recipe | TC24 - TC25 | TC24: **Failed**, TC25: Passed |
| Add Inventory | TC01 - TC09 | TC01: **Failed**, TC02: Passed, TC03: Passed, TC04: Passed, TC05: Passed, TC06: Passed, TC07: Passed, TC08: **Failed**, TC09: Passed|
| Check Inventory | TC10 | TC10: Passed |
| Purchased Beverage | TC11 - TC18, TC26 | TC11: Passed, TC12: Passed, TC13: Passed, TC14: Passed, TC15: Passed, TC16: Passed, TC17: Passed,         TC18: Passed, TC19: Passed, TC26: **Failed** |
  
> **Passed** : 26 | **Failed** : 5 | **Success Rate** 80% 