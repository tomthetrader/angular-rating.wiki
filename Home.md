Note that in this project there are several changes required to make the data persist in localstorage.

In controllers.js we need:



    $scope.$watch('songs', function (newValue, oldValue) {
  		// Write your code here
  		if (newValue !== oldValue) {
  			songService.put($scope.songs);
		}
	}, true);



