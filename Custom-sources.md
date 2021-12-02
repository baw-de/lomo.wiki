With the custom source filling types it is possible to define arbitrary sources in the lock chamber. Each source is defined by the position on longitudinal chamber axis, its length of influence and a momentum factor. The length of influence determines which computational nodes are influenced by the source. The given source over time is distributed to all nodes which lay inside the range `position ± lengthOfInfluence/2`. The momentum factor determines the longitudinal momentum which enters the chamber in the source region together with the volume flux. It can be used to condsider nozzles which are perpendicular or in an angle to the chamber axis.

The custom sources can be either defined in the **LoMo** GUI using the `Custom sources from file` filling type or with the `Custom sources API` filling type which is available only as an API to **LoMo** or as XML element in the [[XML case file]].

## Custom sources from file
This filling type allows to load a file containing the position, length of influence and momentum factor and the volume flux over time for each source in the chamber. All data has to be provided in a plain text file and delimited by spaces.

### File format

    # [position in longitudinal chamber axis in meter 1] [length of influence in meter 1] [momentum factor 1]
    # [position in longitudinal chamber axis in meter 2] [length of influence in meter 2] [momentum factor 2]
    # ...
    [time in seconds 1] [inflow in m³/s 1] [time in seconds 2] [inflow in m³/s 2] ...
    ...

**Example**

    # 30.0 2.0 0.0
    # 35.0 2.0 0.0
    # 40.0 2.0 0.0
    # 45.0 2.0 0.0
    # 50.0 2.0 0.0
    1.0 10.0 1.0 10.0 1.0 0.0 1.0 5.0 2.0 10.0
    2.0 10.0 2.0 10.0 2.0 1.0 1.0 10.0 5.0 20.0
    ...

## Custom sources (API)
The filling type `Custom sources (API)` is not available directly in the **LoMo** GUI, but in the Java API of **LoMo**. The filling type can be initiated by the class [CustomSourceFillingType](../blob/master/src/main/java/de/baw/lomo/core/data/CustomSourceFillingType.java). An object of this type provides the `addSource` method. A new source is constructed from the [CustomSource](../blob/master/src/main/java/de/baw/lomo/core/data/CustomSource.java) class. 

See [Headless.java](../blob/master/src/main/java/de/baw/lomo/core/DemoApp.java) for an example on how to run **LoMo** without GUI.

```java
...
CustomSourceFillingType myFillingType = new CustomSourceFillingType();
CustomSource source = new CustomSource(1.0, 1.0, 0.0);
source.setData(new double[] {1.0, 2.0, 3.0}, new double[] {0.0, 5.0, 10.0});
myFillingType.addSource(source);
data.setFillingType(myFillingType) // the Case object is initiated in Headless.java
...
```

The `Custom sources (API)` filling type is available as XML element which can be added to the [[XML case file]]:

    <customSourceFillingType>
        <source>
            <lengthOfInfluence>0.0</lengthOfInfluence>
            <momentumFactor>0.0</momentumFactor>
            <position>1.0</position>
            <sourceLookup>
                <entry key="0.0">1.0</entry>
                <entry key="500.0">2.0</entry>
                ...
            </sourceLookup>
        </source>
        ...
    </customSourceFillingType>

Please contact us, if you need further information on custom sources.