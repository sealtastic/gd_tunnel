# Update 0.842

I've made a few changes to Atom;)
## "partmod"

You're now able to use the :FindFirstChild() function in atom:
`partmod findChild [instance] [string]`
Which would be similar to `[instance]:FindFirstChild([string])`
(Sets !NEW to the found instance, otherwise, nil)

I've also added the ability to fetch children of an instance with a number
`partmod getChildNum [instance] [number]`
I've added this to allow people to loop over the children of an instance.
(Sets !NEW to the instance, otherwise, nil)

Finally, i've added the ability to get the class name of an instance
partmod getClassName [instance]
(Sets !NEW to the instance's classname in string)

## "new"

You're now able to create any roblox class by placing their className as the first arg. This should be used rather than the hardcoded string -> classnames.

## "print"

You're now able to print variable's & other stuff

## Atom

You no longer need to place a loop statement at the bottom of your script if a link statement has been declared.

- Added random tab (2.0 levels & below)

Enjoy^^
