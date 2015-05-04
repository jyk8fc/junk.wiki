FullCalendar Javascript Plugin: Dynamically Modifying CSS
=========================================================
Originally By Kenny Wright

Updated By Saul Brodsky

Converted to Markdown by Jonathan Kim

## Tutorial Purpose

The purpose of this tutorial is to teach you how to modify the FullCalendar javascript plugin to dynamically modify css features on certain FullCalendar events. This tutorial will provide a step-by-step example of highlighting calendar days when dragging external events.

## What is FullCalendar?

FullCalendar is a javascript plugin for displaying calendars and scheduling events on them. It has different views for days, weeks, and months. For more information about the basic features and the documentation, visit [their website](http://arshaw.com/fullcalendar/). For information on integrating FullCalendar with CakePHP, see the tutorial by Jeff Hall [here](https://github.com/uva-slp/tutorials/blob/master/cakephp/full-calendar-intro/index.md).
![There should be a screenshot of the calendar here.](fullcalendar.png)

## Dragging External Events

When a user drags an external event, two functions from fullcalendar.js are involved: `dragStart()` and `dragStop()`. Intuitively, `dragStart()` is called when the user begins dragging the event, and `dragStop()` is called when the user is finished dragging.
Each function has three parameters: `_dragElement`, `ev`, and `ui`
* `_dragElement` is the Event Object being dragged
* `ev` represents the javascript event for the object being dragged. It holds low-level information such as click coordinates
* `ui` holds the jQuery UI Object
For more information, view the Full Calendar [api](http://arshaw.com/fullcalendar/docs/).
For modifying css features, only `_dragElement` is needed.

## Using Javascript to Modify CSS

Each html element on a webpage has a style object that can be modified using Javascript, see [here](http://www.w3schools.com/jsref/dom_obj_style.asp) for a full list of modifiable css features. The javascript methods `getElementById()` and `getElementByTagName()` can be used to find html elements with the given id and class, respectively. Here is an example function for modifying an element with a given class named matchClass:
```javascript
function replaceContentInContainer(matchClass,content) {
    var elems = document.getElementsByTagName('*'), i;
    for (i in elems) {
        if((' ' + elems[i].className + ' ').indexOf(' ' + matchClass + ' ')
                > -1) {
            elems[i].innerHTML = content;
        }
    }
}
```

## Changing the Background of Days in FullCalendar

By combining the two previous sections, you can dynamically change the color of FullCalendar days when dragging external events. Let's say you want to highlight weekend days as red, to tell the user not to drop events on weekends. First find the class of weekend days on the calendar: as of version 1.6.1 they are `"fc-day fc-sun"` and `"fc-day fc-sat"`. Here is some example code which changes the color:
```javascript
function dragStart(_dragElement, ev, ui) {
    replaceContentInContainer("fc-day fc-sun");
    replaceContentInContainer("fc-day fc-sat");
}
 
function replaceContentInContainer(matchClass) {
    var elems = document.getElementByTagName('*'), i;
    for(i in elems) {
        if((' ' + elems[i].className + ' ').indexOf(' ' + matchClass + ' ') > -1) {
            elems[i].style.backgroundColor = "#FF0000";
        }
    }
}
```
* Note: this permanently changes the background color of weekends to red. If you only want them red while dragging events, you will have to undo the color change during dragStop().