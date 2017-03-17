to add a new view in this component's Dashboard follow these steps:

***

1. go to this address and open the file:

`C:\xampp\htdocs\ehsan\administrator\components\com_componentbuilder\models\componentbuilder.php`

2. find the code below:

`$viewGroups = array(
			'main' => array(`

3. in the 'main' array add this value:

`png.new_view.add`

4. now find the code below"

`$viewAccess = array(`

5. now in the above array add these codes:

`'new_view.access' => 'new_view.access'`

and:

`'new_view.dashboard_add' => 'new_view.dashboard_add'`

6. go to this address:

`C:\xampp\htdocs\ehsan\administrator\components\com_componentbuilder\assets\images\icons`

7. add an icon/image and name it : `new_view_add.png`

8. create or copy Model and View and Controller, and name them 'ComponentbuilderModelNew_view' and ... .






