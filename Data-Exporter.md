A web application built on top of Historical Datastore API for access to registry, filtering, and data export using a web browser.

  

## Filtering

Data sources can be filtered per column using the following operators: `<, <=, >, >=, =, *, !, {, }, ||,&&, [empty], [nonempty], rgx`. More about filtering operators is available [here](https://github.com/koalyptus/TableFilter/wiki/4.-Filter-operators).  
Examples:  
Filtering based on a single keyword:
![Filtering_single](https://github.com/linksmart/historical-datastore/wiki/figures/filter1.png)
Filtering based on multiple keywords:
![Filtering_multiple](https://github.com/linksmart/historical-datastore/wiki/figures/filter2.png)
## Exporting Historical Data

The historical data of filtered data sources can be exported given an interval, a set of attributes, and the output format.  
* **Attributes:** A comma separated selection of the given attributes, with any order.
![Expot data](https://github.com/linksmart/historical-datastore/wiki/figures/export_data.png)