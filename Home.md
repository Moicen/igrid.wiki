Igrid API
=========
Igrid is a lightweight jQuery plugin for data manipulations. 
It decorates a `<table>` element to show mutlple rows of data, support click to sort, paging, show subGrid.
Developers can also use the advance options to give more custom and powerful manipulations for user.

## Usage ##

* Common usage 
	```javascript
	//define init options
	var options = {
            cols: [
                { field: "Id", label: "Id", hide: true },
                { field: "Code", label: "Code", width: 120, sortable: true, format: "link", formatter: function (val, row) { return "Detail?id=" + row.Id; } },
                { field: "InType", label: "InType", width: 80, format: "select", formatter: { "1": "Produce", "2": "Purchase", "3": "Return"} },
                { field: "Status", label: "Status", width: 80, format: "checkbox" },
                { field: "Quantity", label: "Quantity", align: "right", edit: { enable: true, type: "integer" }, width: 100 }
                { field: "CreateTime", label: "CreateTime", format: "date", formatter: "yyyy-MM-dd HH:mm:ss" sortable: true, width: 100 },
                { field: "Action", label: "Action", nondata: true, width: 100 }
            ],
            request: {
                url: "Query",
                sidx: "CreateTime",
                sord: -1,
                loadonce: false
            }
    	};
    //init the igrid.
	var igrid = $("#list").igrid(options);
	```

* Add an action column after data loaded 
	```javascript
	handler: {
        onLoadComplete: function (data, start, end) {
            var edit, del;
            for (var i = start - 1; i <= end - 1; i++) {
                var row = data[i];
                edit = "<a class='btn btn-theme btn-sm' title='edit' data-toggle='tooltip' data-placement='top'" 
                	 + " href='Update?id=" + row.Id + "'><i class='fa fa-pencil'></i></a>";
              	del = "<a class='btn btn-theme btn-sm' title='delete' data-toggle='tooltip' data-placement='top' "
                    + " onclick='Delete(" + row.Id + ")' ><i class='fa fa-trash-o'></i></a>";
                igrid.setCell(i + 1, "Action", edit + del);
            }
        }
    }
	```
* Use `customCol` property to init a custom column 

	```javascript
	customCol: {
        label: "Action",
        width: 50,
        content: function (ridx, rowData) {
            var del = $("<button class='btn btn-theme btn-sm' type='button' title='delete'><i class='fa fa-trash-o'></i></button>").tooltip().click(function (e) {
	                e.stopPropagation();
	                grid.delRowData(ridx);
                });
            return [del];
        }
    }
	```
* Verify inputs before row save 

	```javascript
	handler: {
       beforeCellSave: function (value, field, ridx) {
            if (!value && value !== 0) {
                VOG.Alert("The input is required！", "warning");
                return false;
            }
            if (value < 0) {
                VOG.Alert("Quantity must be greater then 0！", "warning");
                return false;
            }
            return value;
        }
    }
	```
* Use SubGrid to show detail information of each row

	```javascript
	subGrid: {
        enable: true,
        options: {
            cols: [
                { field: "ColorCode", label: "ColorCode", width: 80 },
                { field: "ColorName", label: "ColorName", width: 100 },
                { field: "SizeNumber", label: "SizeNumber", width: 80 },
                { field: "SizeName", label: "SizeName", width: 100 },
                { field: "BarCode", label: "BarCode", width: 150 },
                { field: "Quantity", label: "Quantity", align: "right", width: 100 }
            ],
            paginator: { paging: false },
            request: {
                url: "GetItems",
                sidx: "StyleNo",
                sord: -1
            },
            paramFn: function(row) {
            	// Generate subgrid's request param by each row data of parent grid.
                return { orderId: row.Id };
            }
        }
    }
	```