For basic information take a look at **Readme** document. 

**Delegate API**:

* [CVCalendarViewDelegate](https://github.com/Mozharovsky/CVCalendar/wiki/CVCalendarViewDelegate)
* [CVCalendarViewAppearanceDelegate](https://github.com/Mozharovsky/CVCalendar/wiki/CVCalendarViewAppearanceDelegate)
* [CVCalendarViewAnimatorDelegate](https://github.com/Mozharovsky/CVCalendar/wiki/CVCalendarViewAnimatorDelegate)

**Notes**

* If you want to show dot marker for specific dates, in addition to implement ```dotMarker:shouldShowOnDayView``` in the ```CVCalendarViewDelegate```, you need to also implement ```dotMarker:colorOnDayView```. Otherwise, there'll be an runtime error.