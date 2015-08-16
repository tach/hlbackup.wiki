# Specifications

1. Read command-line options.
 * main(), parse_keep()
2. Find and set target directory to KEEP from options.
 * create_keepdirs()
3. Find existing directory and compare above target to KEEP.
 * main()
4. Remove directory if the directory doesn't exist in KEEP target.
 * main()

## How to keep backup directories

```
DEFAULT = { 'year' => 2,
            'month' => 6,
            'week' => 6,
            'day' => 7 }
```

example:

Running date: 2015-08-16

* 2014-01-01 (year=2)
* 2015-01-01 (year=1)
* 2015-03-01 (month=6)
* 2015-04-01 (month=5)
* 2015-05-01 (month=4)
* 2015-06-01 (month=3)
* 2015-07-01 (month=2)
* 2015-07-12 (week=6) Sun.
* 2015-07-19 (week=5) Sun.
* 2015-07-26 (week=4) Sun.
* 2015-08-01 (month=1)
* 2015-08-02 (week=3) Sun.
* 2015-08-09 (week=2) Sun.
* 2015-08-10 (day=7)
* 2015-08-11 (day=6)
* 2015-08-12 (day=5)
* 2015-08-13 (day=4)
* 2015-08-14 (day=3)
* 2015-08-15 (day=2)
* 2015-08-16 (day=1, week=1) Sun.

## Algorithm

* year
 * reduce "year to keep" to zero
 * set "YYYY/01/01" to keep array.
* month
 * reduce "month to keep" to zero
 * set "YYYY/MM/01" to keep array.
* week
 * reduce "week to keep" to zero
 * also back to suundays.
 * set "YYYY/MM/DD" to keep array.
* day
 * reduce "day to keep" to zero
 * set "YYYY/MM/DD" to keep array.
