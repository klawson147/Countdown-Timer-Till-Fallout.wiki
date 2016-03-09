
<p style="text-align:center"><b>Countdown to Fallout</b></p>

<img src='http://s29.postimg.org/z9t8l9xjr/Homescreen.png' border='0' alt="Homescreen"/>

    var dateCompRel = NSDateComponents()
        dateCompRel.day = 10
        dateCompRel.month = 11
        dateCompRel.year = 2015
        dateCompRel.hour = 0
        
        var calendar = NSCalendar(calendarIdentifier: NSGregorianCalendar)
        var releaseDate = calendar?.dateFromComponents(dateCompRel)
        var currentDate = NSDate()
        
        
        var dateDurationComp = calendar?.components(
            NSCalendarUnit.CalendarUnitSecond,
            fromDate: currentDate,
            toDate: releaseDate!,
            options: nil)
        var secsToRelease = dateDurationComp?.second
        var minsToRelease = secsToRelease! / 60
        var hoursToRelease = (minsToRelease / 60)
        var daysToRelease = (hoursToRelease / 24)
        
        var secDiff = secsToRelease! % 60
        var minDiff = minsToRelease % 60
        var hourDiff = minsToRelease / 60
        var dayDiff = 0
        
        while (hourDiff > 24) {
            dayDiff++
            hourDiff -= 24
        }
        
        var timeNow = NSString(format: "%02dd:%02dh:%02dm:%02ds", dayDiff, hourDiff, minDiff, secDiff)
        
        updateTimeLabel(timeNow)
        flashTicker()
    }