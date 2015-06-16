Igrid API
=========
Igrid是一款轻量级的jQuery数据操作插件。
它为指定的`<table>`元素添加修饰以便于显示和操作多行数据，支持点击表头排序、分页、显示子表格等。
开发人员可以使用高级配置为用户提供更多自定义和更强大的操作功能。

[TOC]

## 使用示例 ##

* 普通使用
    ```javascript
	//定义初始化配置项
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
    //初始化<table>元素为Igrid对象.
	var igrid = $("#list").igrid(options);
    ```

* 当数据加载完成后添加一列自定义的操作列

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

* 使用`customCol`属性初始化用于自定义操作的列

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

* 在行数据保存前进行校验 

    ```javascript
	handler: {
        beforeCellSave: function (value, field, ridx) {
            if (!value && value !== 0) {
                VOG.Alert("请输入入库数量！", "warning");
                return false;
            }
            if (value < 0) {
                VOG.Alert("数量必须大于0！", "warning");
                return false;
            }
            return value;
        }
    }
    ```

* 使用子表格(`subGrid`)为每行显示更多明细数据 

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
            	// 使用主表格的行数据生成子表格的远程请求参数
                return { orderId: row.Id };
            }
        }
    }
	```