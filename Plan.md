# NOTES
* Make cancel button in table reservation process pages
* Make footer with contact information
* Default booking through our web service on arbitrary day books table for full restaurant workday (resto opening time - closing time). If in future restaurants will prefer another layout, this is negotiable.

# Tehnoloogiad ja kodeerimiskeeled
### Framework

* [Yii](http://www.yiiframework.com/)

### Database
* MySQL

### Languages
* HTML
* CSS
* PHP
* JavaScript
* JQuery

### Misc
* Composer

### Server
* Microsoft Azure

# Team responsibilities
* Olga Stepanova - testing, front-end, back-end
* Julia Sannikova - front-end
* Roman Shumailov - back-end

No team lead because everyone is irresponsible

# Task management
Every Thursday after lab we also have team meeting, where we discuss
1. What was done during the weekend by every team member
1. Update and make changes to plan, issues if needed


For tasks division and assigning we will be using git issue tracker system.

!Note. Olga will be in Italy 3-10th of March and we will be just sitting here being jealous.

# Project plan by phases

## Applicable to every phase
* [(X)HTML validation (1p)](https://courses.cs.ut.ee/2015/vl/spring/Main/Kehtivus)
* [CSS validation (1p)](https://courses.cs.ut.ee/2015/vl/spring/Main/Kehtivus)
* Design, content, JavaScript, server-side, database must be separated (1p)
* Follow [MVC](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) pattern
* [POST, GET, PUT, HEAD etc. proper usage (1p)](https://courses.cs.ut.ee/2015/vl/spring/Main/API)
* [URIs proper usage](https://courses.cs.ut.ee/2015/vl/spring/Main/API)
* Try to develop in a way that main functionality will work without JavaScript on every phase

## Phase 1
* Git repository set up(1p)
* Prototype(1p)

## Phase 2

### General
* Project plan(1.2p done in Phase1)
* Project set up in test environment (Windows Azure server)(1p)
* Database is designed

### Functional
* Project development started

### Usage of development technics
* [Connection with database enabled](https://courses.cs.ut.ee/2015/vl/spring/Main/Andmebaas) (Roman)(1p)

## Phase 3

### Functional
* Authentication system implemented (Our own registration system, 3rd party authentication (facebook)) (Olga)
* Basic design of all webapp pages (Julia)
* Implement main design of main page
* Implement restaurants grid display on main page
* Implement restaurants filtering on main page
* Make restaurants clickable

### Usage of development technics
* JavaScript usage (Olga)
* [Authentification](https://courses.cs.ut.ee/2015/vl/spring/Main/Autentimine) (Olga)(1.2p)
* [Data push](https://courses.cs.ut.ee/2015/vl/spring/Main/AndmeteSurumine)(1p)
* [Ajax](https://courses.cs.ut.ee/2015/vl/spring/Main/AJAX)(1.2p)
* [Database data presentation (incl. JOIN)](https://courses.cs.ut.ee/2015/vl/spring/Main/Andmebaas) (Roman)(1.2p)
* [Aggregated data presentation (i.e GROUP BY)](https://courses.cs.ut.ee/2015/vl/spring/Main/Andmebaas)(1.2p)

## Phase 4

### Functional
* Implement user profile editing (also connection with database)
* Implement main design of booking (basic, without JavaScript) 1st phase (including restaurant description + Google Maps and filtration)
* Implement 2nd phase booking page (with automatic prefilling in case user is logged in)
* Implement 3rd phase booking confirmation page (APC cache)

### Usage of development technics
* [Partial disconnected usage](https://courses.cs.ut.ee/2015/vl/spring/Main/Offline)(1p)
* [Optimization](https://courses.cs.ut.ee/2015/vl/spring/Main/Optimeerimine) (caching of restaurants' info, PHP)(1p)
* [Ajax viited](https://courses.cs.ut.ee/2015/vl/spring/Main/AJAX) (bookmarks)(1p)
* Meldimine (Pärast sisselogimist suunatakse kasutajat lehele, kuhu ta minna soovis.(1p)
* Data available only to those logged in must exist

## Phase 5

### Functional
* Implement filtering
* Implement autofill of data on booking if user is logged in
* Implement restaurant profile editing

### Technics
* Automated test (Olga)
* Performance testing (Olga)

## Phase 6

### Functional
* Implement restaurant table management
* Implement feedback
* Support different devices, resolutions and browsers

## Phase 7

### Functional
* Main functionality must work without JavaScript
* Back-Forward proper browser buttons
* Performance and automated testing (full)
* Also reserved as phase to complete everything that was undone due to any reasons