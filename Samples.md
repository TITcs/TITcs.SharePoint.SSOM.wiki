# Samples
## Infinity Scroll

JavaScript file:

```JavaScript
(function () {
    'use strict';


    var _totalItemsLoaded = 0;
    var _lastPosition = "";
    var _pageSize = 10;
    var _pagingLoading = false;

    $(document).ready(function () {

        var $win = $(window);
        var $s4workspace = $("#s4-workspace");

        $s4workspace.scroll(function() {

            if (!_pagingLoading) {

                var scrollPosition = $s4workspace.scrollTop() + $s4workspace.height();

                if (scrollPosition >= $("#s4-bodyContainer").height()) {

                    populateData();
                }
            }
        });
    });

    function populateData() {

        _pagingLoading = true;

        $.ajax({
            url: "/services/myservice.sps",
            data: {
                lastPosition: _lastPosition,
                pageSize: _pageSize
            }
        }).done(function(response) {
            
            if (response.success) {

                var items = response.data.items;

                _totalItemsLoaded += items.length;
                _lastPosition = response.data.lastPosition;
                
                if (items.length > 0) {

                    //TODO

                    _pagingLoading = false;
                }

                if (_totalItemsLoaded >= response.data.totalItems) {
                    $("#s4-workspace").off("scroll");
                }
            };

        });

    }

})();
```

MyService class file:

```C#
public class MyService : ServiceBase
    {
        private readonly MyRepository _repository;
        public MyService()
        {
            _repository = new MyRepository();
        }

        [Route]
        public object GetAllAprovado()
        {

            var lastPosition = Model.lastPosition;
            uint pageSize = Convert.ToUInt32(Model.pageSize);
                
            _repository.RowLimit = pageSize;

            SharePointPagedData<Item> result = _repository.GetAll(lastPosition);

            return Ok(new
            {
                items = result.Data,
                lastPosition = result.LastPosition,
                totalItems = result.TotalItems
            });
        }
    }
```