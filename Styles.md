```plaintext
This page describes how to customize calendar styles by using css selector.
```

```less
// This code follows less-like styles.
.pignose-calendar {
    // The wrapper of calendar (root).

    &.pignose-calendar-{light | dark} {
    }

    &.pignose-calendar-{default | reverse} {
    }

    .pignose-calendar-top {
        .pignose-calendar-top-nav {
            &.pignose-calendar-top-prev,
            &.pignose-calendar-top-next {
            }

            .pignose-calendar-top-icon {
                &.icon-arrow-left,
                &.icon-arrow-right {
                }
            }
        }

        .pignose-calendar-top-date {
            .pignose-calendar-top-month {
            }

            .pignose-calendar-top-year {
            }
        }
    }

    .pignose-calendar-header {
        .pignose-calendar-week {
            &.pignose-calendar-week-{sun|mon|tue|wed|thu|fri|sat} {
            }
        }
    }

    .pignose-calendar-body {
        .pignose-calendar-row {
            .pignose-calendar-unit {
                &.pignose-calendar-unit-{sun|mon|tue|wed|thu|fri|sat} {
                }

                &.pignose-calendar-unit-date {
                    a {
                    }

                    .pignose-calendar-button-schedule-container {
                        .pignose-calendar-button-schedule-pin {
                            &.pignose-calendar-button-schedule-pin-{:eventname} {
                            }
                        }
                    }
                }

                &.pignose-calendar-unit-active {
                    &.pignose-calendar-unit-first-active,
                    &.pignose-calendar-unit-last-active {
                    }
                }

                &.pignose-calendar-unit-range {
                    &.pignose-calendar-unit-range-first,
                    &.pignose-calendar-unit-range-last {
                    }
                }

                &.pignose-calendar-unit-toggle-active {
                }

                &.pignose-calendar-unit-toggle-inactive {
                }
            }

            &.pignose-calendar-unit-disabled {
                &.pignose-calendar-unit-disabled-weekdays {
                }

                &.pignose-calendar-unit-disabled-range {
                    &.pignose-calendar-unit-disabled-multiple-range {
                    }
                }
            }
        }
    }
}
```