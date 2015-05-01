Note that in this project there are several changes required to make the data persist in localstorage.

In controllers.js we need:



    $scope.$watch('songs', function (newValue, oldValue) {
  		// Write your code here
  		if (newValue !== oldValue) {
  			songService.put($scope.songs);
		}
	}, true);

Note the new parameter "true" at the very end of the $watch method.

Then in index.html we need to change the ng-repeat parameter to track by $index

    <tr ng-repeat="song in songs track by $index">  
            <!-- track by for persistant localstore in HTML5 -->


All these issues are explained in the comments at the following page:
http://g00glen00b.be/introduction-angularjs-filter-factory/
