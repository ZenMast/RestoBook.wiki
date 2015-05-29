

# BronRest
Nowadays most of organizational questions can be solved and arranged online. And Estonia is considered one of the most "up to date" countries in terms of online services and products. Unfortunately, such basic operation as booking restaurant table online is not possible in Estonia, we decided to fix that. During course of "Web application development" we are going to make application that allows users to book tables online without much trouble.

---

Team members:
* Olga Stepanova
* Julia Sannikova
* Roman Shumailov

---

### Phase 1
* Every team member added file to the code repo and edited another team member's file.
* Designed [prototype](https://github.com/ZenMast/RestoBook/wiki/Prototype)(1p) 
* Create repository github(1p)
* Presentation(0.5p)
* Summary:2.5p

### Phase 2
* Designed [project plan](https://github.com/ZenMast/RestoBook/wiki/Plan)(1.2p)
* Set up [test environment](http://restobook.azurewebsites.net/) and uploaded project there (in whatever state it is)(1p)
* Started project development
* [HTML validates](http://validator.w3.org/check? uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)(1p)
* [CSS validates (except bootstrap and 3rd party css libraries)](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)(1p)
* Kujundus, sisu ja loogika eraldatud(1p)
* Authorization(1.6p)
* Summary:6.8p

#### Functional
* Authentication implemented

### Phase 3
* Javascript(sign up form prefill with facebook data)
* [Authentication with facebook](https://courses.cs.ut.ee/2015/vl/spring/Main/Autentimine)(1.2p)
* [CSS validates (except bootstrap and 3rd party css libraries)](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)(1p)
* [HTML validates](http://validator.w3.org/check?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)(1p)
* Set up database connection(https://courses.cs.ut.ee/2015/vl/spring/Main/Andmebaas) (3.6p)
    * Data saving to db and query from enabled
    * JOIN operation present (class TableSearch.php, line 55)
    * Aggregation by COUNT present (class RestaurantSearch.php, line 45)
* Kujundus, sisu ja loogika eraldatud(1p)
* [Ajax usage](https://courses.cs.ut.ee/2015/vl/spring/Main/AJAX)(1.2p)
* Presentation(1p)
* Summary:10p

### Phase 4
* [Webapp optimization](https://courses.cs.ut.ee/2015/vl/spring/Main/Optimeerimine) - [report](https://github.com/ZenMast/RestoBook/wiki/Webapp-optimization-report)(1p)
* [Partial offline website usage](https://courses.cs.ut.ee/2015/vl/spring/Main/Offline) - You can view users table when offline due to the client-side caching (1p)
* [CSS validates (except bootstrap and 3rd party css libraries)](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)(1p)
* [HTML validates](http://validator.w3.org/check?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)(1p)
* Kujundus, sisu ja loogika eraldatud(1p)
* [Data push - long polling on bookings page](https://courses.cs.ut.ee/2015/vl/spring/Main/AndmeteSurumine)(1p)
* Meldimine(1p)
* [AJAX bookmarks](https://courses.cs.ut.ee/2015/vl/spring/Main/AJAX). Implemeted using [pjax](https://github.com/yiisoft/jquery-pjax) on [bookings management page](http://restobook.azurewebsites.net/index.php?r=booking%2Findex)(1p)
* With javascript making changes in page by responding to user actions(1p)
* Summary:9p

### Phase 5
* [Load Test](https://courses.cs.ut.ee/2015/vl/spring/Main/Testid) -  [report](https://github.com/ZenMast/RestoBook/wiki/Load-test-report)(1.2p)
* [CSS validates (except bootstrap and 3rd party css libraries)](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)(1p)
* [HTML validates](http://validator.w3.org/check?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)(1p)
* Kujundus, sisu ja loogika eraldatud(1p)
* Presentation(0.375p)
* Summary:4.575p

#### Functional
* Updated app interface
* Main page with restaurants grid layout implemented (restaurants are clickable)
* Restaurants filtering on main page implemented
* Admin management implemented
* Booking pages along with functionality implemented
* Data autofill if user is logged in implemented

### Phase 6
* [CSS validates (except bootstrap and 3rd party css libraries)](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)(1p)
* [HTML validates](http://validator.w3.org/check?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)(1p)
* [Automated Test](https://courses.cs.ut.ee/2015/vl/spring/Main/Testid) -  [report](http://kodu.ut.ee/~zen_mast/RestoBook/TestReport.html). Selenium based, reporting made using ExtentReports. (1p)
* Kujundus, sisu ja loogika eraldatud(1p)
* Presentation(0.5p)
* Summary:4.5p

#### Functional
 * Nothing

### Phase 7
* [CSS validates (except bootstrap and 3rd party css libraries)](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)(1p)
* [HTML validates](http://validator.w3.org/check?uri=http%3A%2F%2Frestobook.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)(1p)
* Kujundus, sisu ja loogika eraldatud(1p)
* Support different devices, resolutions and browsers -  [browsershots](http://browsershots.org/http://restobook.azurewebsites.net/) (4p)
* Main functionality must work without JavaScript(1p)
* Back-Forward proper browser buttons(2p)
* [Correct HTTP requests usage (POST, GET, PUT, HEAD etc)] (https://tools.ietf.org/html/rfc2616#section-9) (1p)
* [Correct URIs usage] (http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#requirements) (1p)
* Functional points (5p)
* Presentation(0.75p)
* Summary:17,75p