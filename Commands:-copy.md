# Make a copy of the _current element_

## Synopsis
`copy` or `cp`

## Description
This command produces a new element of the same type as the _current element_ and copies core properties and attributes effectively creating a copy. Sensitive data such as surface pointers and point sets will not be copied; as the new copy will start dirty it should create its own surface and/or points in the same way as any new element does.

The copy will be placed as the last sibling of the current element. `copy` is recursive, that is it will copy the _current element_'s children (and their children and so on) as well as the _current element_ itself.

## Example:

    /> new Container { name k1 }
    /> find k1
    Current element changed by find/search
    
    (Default Window)/(k1)/> new Circle { name c1 width = 25 }
    (Default Window)/(k1)/> find c1
    Current element changed by find/search
    (Default Window)/(k1)/c1/> siblings
    Siblings of current element in "tuid:Type(Name)" format:
    0:Circle(c1)
    1:Circle()
    2:Circle()
    
    (Default Window)/(k1)/c1/> 

Notice that the name is **not** copied, although the physical appearance of the Circles are the same.
