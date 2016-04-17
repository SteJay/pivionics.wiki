# Find an `Element` by name

## Synopsis
`find ElementName` or `search ElementName`

## Description
This command looks for the first `Element` it can find with a name matching the given `ElementName`. If no matching element is found, the _current element_ will change back to the top level (`Window`).

When used in conjunction with the [[name|Commands:-name]] command, `find` provides a way to jump from any point to any other named point in the tree of elements. When dealing with large multi-level element trees this can be very useful as it precludes the need to use the [[children|Commands:-children]], [[siblings|Commands:-siblings]] and [[exit|Commands:-exit]] commands.

## Example

    /> children
    Children of current element in "tuid:Type(Name)" format:
    0:Container(c1)
    1:Container(c2)
    2:Container(c3)
    
    /> find c2
    Current element changed by find/search
    
    (Default Window)/(c2)/> find c1
    Current element changed by find/search
    
    (Default Window)/(c1)/>



