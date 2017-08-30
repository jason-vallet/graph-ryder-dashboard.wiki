# **Presentation of the View**

The Detangler View is a Visualization tool that enable the user to fully understand the behavior of the Data that he provides.

The Detangler View provides 3 different Panels. Each One is composed of a graph with nodes and links which are representing the Data. On the top of each graph, we have access to many functionalities such as filters or a searching bar.

The Purpose of the View is to observe how are the Data linked one to another. Let's see this by presenting the Data first. Those data come from a forum. Some **Users** are posting content on the forum. They can create a **Post** or they can **Comment** on a Post. Each content is annotate and described with one or multiples **Tags** manually by an Ethnographer.

## The Data

* The User Graph

![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/user_view.png)

The nodes are the users and there is a link between two users is they have interact one with another.
There is one special Filter for this View : The "Remove community managers" button. When checked, the community managers Noémie, Alberto and Nadia are removed from the graph.

***
* The Tag Graph

![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/tag_view.png)

The nodes are the Tags and there is a link between two tags is those two tags have described the same content. The more times the tag is used the bigger is the node.
There is one special Filter for this View : The "Co-occurence intensity" slider. It allows us to remove the weakest or the strongest node (in terms of the number of time the Tag is used) from the graph.

***

* The Post And Comment Graph

![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/PostAndComment_view.png)

The nodes are the Posts (in green) and the Comments (in yellow). There is a link between two contents if one content answer to an other. Be aware that we can answer to a comment or to a post.
There is one special Filter for this View : By default, only the 5 latest Posts and the Associated Comments are displayed. The user can't interact directly with this filter.

## The purpose of the View

With the selection tool, the user will select or remove nodes one each graph. When a node is selected, it become purple. After each selection, the 3 graphs are update and will shown only the corresponding nodes.

***

## Exemple 1
The configuration bellow answer to this request : 
* Show me the users who are not community managers and the content that Match the Tags "regulation" AND (see the Set option) "mobility". Moreover we ask with the "Show Details" functionality all the information we have about the only Post that match this request.

![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/Ex1_1.png)
![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/Ex1_2.png)

## Exemple 2

The configuration bellow answer to this request : 
* Show me the content write by "Alberto" OR "Gehan" OR "steelweaver" and which is taged with "research question" OR "community-based care" OR "design intervention". Moreover we ask with the "Show Details" functionality all the information we have about the Tag "design intervention".

![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/Ex2_1.png)
![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/Ex2_2.png)


## The Functionalities

### The Main Buttons : ![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/main_button.png)

* The "Navigate the graph" button.

This is the default button. You can zoom and observe the graph with this button. You can add a node to the selection if the Ctrl key is pressed too.

* The "Lasso" button.

This tool provide us a way to select multiple nodes at once.

* The "Show Details" button.

When this button is used, a new panel is displayed with all the information of the clicked node. We can use The Ctrl key instead of using this button.

* The "Drag node" button

You can manually move a node to an other position when this button is used.

***

* The "Display label on nodes" slider : 
![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/display_label_button.png)

With this one, we can control, depending one the zoom and the size of the nodes, if the label of the nodes must be displayed or not.

* The search Bar : ![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/search_user.png)

You can select a node directly thanks to the search bar. An autocomplete feature is provided.

* The "Change Layout" buttons : ![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/Change_Layout.png)

You can play a layout Algorithm (Fruchterman Reingold) with the Play button. This allows us to reorganize nicely and with an animation the nodes that are currently display on the graph. The Reset Button can be use to reset to the initial Layout of the nodes.

* The "Show neighbourhood" button : ![](https://github.com/AdrienDuff/graph-ryder-dashboard/blob/master/Images/show_neighbourhood_button.png)

If Checked, we can display not only the selected nodes or the corresponding nodes but the adjacent nodes too.



