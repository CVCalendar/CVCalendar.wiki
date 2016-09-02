## CVCalendarViewAppearanceDelegate

Provides methods for getting user input for customizing particular appearance properties. 
All methods are optional with default values so you can override only those you want to update. 

> **NOTE**: A "day view" means a regular day view. A "**current** day view" means today's day view. A "_out_ day view" means day view out of the presented MonthView

Constructing properties. 

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
spaceBetweenWeekViews | Void | CGFloat | Defines vertical space between week views.
spaceBetweenDayViews | Void | CGFloat | Defines horizontal space between day views. 

Day view's label's text size. 

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
dayLabelWeekdayTextSize | Void | CGFloat | Defines text size for day view's label in normal state. 
dayLabelWeekdayHighlightedTextSize | Void | CGFloat | Defines text size for day view's label in highlighted state. 
dayLabelPresentWeekdayTextSize | Void | CGFloat | Defines text size for **current** day view's label in normal state.
dayLabelPresentWeekdayHighlightedTextSize | Void | CGFloat | Defines text size for **current** day view's label in highlighted state.
dayLabelPresentWeekdayInitallyBold | Void | Bool | Determines whether **current** day view's label's text should be bold or not. 

Day view's label's text color. 

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
dayLabelWeekdayInTextColor | Void | UIColor | Defines color for day view's label's text in normal state. 
dayLabelWeekdayOutTextColor | Void | UIColor | Defines color for **out** (of MonthView) day view's label's text in normal state. 
dayLabelPresentWeekdayTextColor | Void | UIColor | Defines color for **current** day view's label's text in normal state. 
dayLabelWeekdayHighlightedTextColor | Void | UIColor | Defines color for day view's label's text in _highlighted_ state. 
dayLabelPresentWeekdayHighlightedTextColor | Void | UIColor | Defines color for **current** day view's label's text in _highlighted_ state. 

Day view's CircleView background color and alpha. 

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
dayLabelWeekdayHighlightedBackgroundColor | Void | UIColor | Defines color for day view's CircleView. 
dayLabelWeekdayHighlightedBackgroundAlpha | Void | UIColor | Defines alpha for day view's CircleView. 
dayLabelPresentWeekdayHighlightedBackgroundColor | Void | UIColor | Defines color for **current** day view's CircleView. 
dayLabelPresentWeekdayHighlightedBackgroundAlpha | Void | UIColor | Defines alpha for **current** day view's CircleView. 

Dot marker coloring and movement distance. 

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
dotMarkerColor | Void | UIColor | Defines color for dot marker. 
dotMarkerOffset | Void | CGFloat | Defines distance from center on its Day View highlighting. 

Top marker coloring.

Method | Parameters | Return Value | Specification
-------|------------|--------------|--------------
topMarkerColor | Void | UIColor | Defines color for top marker. 