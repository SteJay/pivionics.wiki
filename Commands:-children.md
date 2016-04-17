# Lists the _current element_'s children

## Synopsis
`children` or `child`

## Description
This command produces a list of children with their index number, type and name. The index number is used for commands such as [[enter|Commands:-enter]], and the name can be used by the [[find|Commands:-find]] and [[move to|Commands:-move]] commands for quick access.

## Example:
For this example I have loaded the example altimeter, _piv/altimeter.piv_, and have entered the `Rescale` element that contains everything and listed it, I then use [[find|Commands:-find]] to enter the `Container` named `Marks` and list that.

    (Default Window)/(Altimeter)/Rescale/> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(altback)
    1:Container(Marks)
    2:Text(altitude)
    3:Circle(CentreCircle)
    4:Text(AltLabel)
    5:Text(AltUnit)
    6:Irregular(needle10k)
    7:Irregular(needle1k)
    8:Irregular(needle100)
    9:Text(hPa)
    10:Text(inHG)
    11:Text(hPa_label)
    12:Text(inHG_label)
    Current element changed by find/search
    
    (Default Window)/(Altimeter)/Rescale/(Marks)/> child
    Children of current element in "tuid:Type(Name)" format:
    0:Circle(MinorMarks)
    1:Circle(MajorMarks)
    2:Rotation(text@0)
    3:Rotation(text@1)
    4:Rotation(text@2)
    5:Rotation(text@3)
    6:Rotation(text@4)
    
    (Default Window)/(Altimeter)/Rescale/(Marks)/>