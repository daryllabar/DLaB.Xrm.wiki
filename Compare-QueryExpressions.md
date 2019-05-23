For plugins executing against [RetrieveMultiple](https://docs.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.iorganizationservice.retrievemultiple) calls in which it should selectively perform logic depending on what is being queried for, it can be difficult to tell if the the [QueryExpression](https://docs.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.query.queryexpression) being processed is applicable.  For example, a ColumnSet may have the same columns, but in a different order.  They would generate the same results, and therefor should be considered equal.  The following class can be used to simplify comparisons:

* [ColumnSetComparer](../blob/master/DLaB.Xrm.Core/Comparers/ColumnSetComparer.cs)
* [ConditionExpressionComparer](../blob/master/DLaB.Xrm.Core/Comparers/ConditionExpressionComparer.cs)
* [FilterExpressionComparer](../blob/master/DLaB.Xrm.Core/Comparers/FilterExpressionComparer.cs)
* [OrderExpressionComparer](../blob/master/DLaB.Xrm.Core/Comparers/OrderExpressionComparer.cs)
* [PagingInfoComparer](../blob/master/DLaB.Xrm.Core/Comparers/PagingInfoComparer.cs)
* [QueryExpressionComparer](../blob/master/DLaB.Xrm.Core/Comparers/QueryExpressionComparer.cs)

``` C#
if(new ColumnSetComparer().Equals(cs, columnSet)){
   // They match!
}
```

The calls have been simplified even more so by the ```IsEqual``` Extension methods added for ```ColumnSet```, ```FilterExpression```, ```PagingInfo```, and ```QueryExpression```

``` C#
if(qe1.IsEqual(qe2)){
   // They match!
}

// Or maybe just check ColumnSets
if(qe.ColumnSet.IsEqual(cs){
   // They match!
}
```
