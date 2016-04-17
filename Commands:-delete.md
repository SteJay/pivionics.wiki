# Delete the _current element_

## Synopsis
`delete` or `remove`

## Description
This command deletes the _current element_ and all of its descendants (children, children of children, etc).
The _current element_ will be set to the parent to avoid an inconsistent editor state. Note that by deleting an element, the indexes subsequently given by the [[siblings|Command:-siblings]] command will have changed.

## Example

    /> new Circle
    /> child
    Children of current element in "tuid:Type(Name)" format:
    0:Circle()
    /> cd child 0
    Current element changed to child:0
    
    (Default Window)/Circle/> delete
    (Default Window)/> child
    Children of current element in "tuid:Type(Name)" format:
    
    (Default Window)/> 
