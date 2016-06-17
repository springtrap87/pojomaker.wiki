<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl">

Class Name: <input type="text" ng-model="className"></input><br>

<p><u>Add A new Variable</u></p>
<p>access:<select id="restrictions" ng-model="access" ><option  ng-repeat="x in restrictions">{{x}}</option></select></p>
<p>type:<select ng-model="type"><option  ng-repeat="y in types">{{y}}</select></p>
<p>name:<input ng-model="varname"></input></p>
<button ng-click="addVar()">Add Variable</button>
<div id="pojoEntrys">
<p>public class {{className}} {</p>

<p ng-repeat="v in variables">{{v}}</p>
<p ng-repeat="s in setters">{{s}}</p>
<p ng-repeat="g in getters">{{g}}</p>
<p>{{className}}({{cparam}}){</p>
<p ng-repeat="b in cblock">{{b}}</p>
<p>}</p>
<p>}</p></div>
</div>

<script>

var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
    $scope.className = "NewClass";
   
$scope.cblock=[];
//6.10 12:42
//$scope.cparam="";

    $scope.restrictions=["public","private"];
    $scope.types=["int","double","String","Object"];
$scope.getters=[];$scope.setters=[];
    $scope.variables=[];
    $scope.addVar=function(){$scope.variables.push($scope.access+" "+$scope.type+" "+$scope.varname+";");
    if($scope.access=="private"){$scope.setters.push("public void set_"+$scope.varname+"("+$scope.type+" "+$scope.varname+"P){"+$scope.varname+"="+$scope.varname+"P;}");
	$scope.getters.push("public "+$scope.type+" get_"+$scope.varname+"(){return "+$scope.varname+";}");
    }
   $scope.cblock.push($scope.varname+"="+$scope.varname+"P;");
//6.10 12:42
  // if($scope.cblock.size()==1){$scope.cparam+=$scope.type+" "+$scope.varname+"P";}
// else if($scope.cblock.size>1){$scope.cparam+=","+$scope.type+" "+$scope.varname+"P";}
}

    
   


});
</script>
</body>
</html>