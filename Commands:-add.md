# Add a new `Element`

## Synopsis
`add TypeName` or `new TypeName`

## Description
This command adds a new `Element` of the given type `TypeName` as a child of the _current element_. This can be any type for which a _creator funtion_ has been registered; a full list of available types can be found by using the `types` command [[(see here)|Commands:-types]].

## Encapsulating settings
You can add settings to an add command by encasing them in curly brackets/braces - do not attempt to nest add statements in the editor - this is not compatible with the editor and produces undesired and unpredictable behaviour.

When using curly brackets, ensure you leave a space before and after each one.

## Examples

    /> add Circle { width = 100 }
    /> new Box { name MyBox height = 200 width = 200 cx = 100 cy = 100 }
    /> children
    Children of current element in "tuid:Type(Name)" format:
    0:Circle()
    1:Box(MyBox)
    />

