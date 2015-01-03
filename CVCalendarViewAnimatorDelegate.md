## CVCalendarViewAnimatorDelegate

Provides methods for user custom animations on day view selection. 

_CVCalendarDayViewControlCoordinator_ - Handles touch events on DayViews. 

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
animateSelection:withControlCoordinator | CVCalendarDayView, CVCalendarDayViewControlCoordinator | Void | Takes responsibility for animating day view's selection. 
animateDeselection:withControlCoordinator | CVCalendarDayView, CVCalendarDayViewControlCoordinator | Void | Takes responsibility for animating day view's deselection. 