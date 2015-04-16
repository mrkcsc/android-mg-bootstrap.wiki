## MG Delay

A simple helper wrapper class for RxJava to create simple delay and looping observables.

#### Usage

```java

// Simple five second delay,
MGDelay.delay(5000).subscribe(aVoid -> { });

// Loop on an interval.
MGDelay.delay(1000, true).subscribe(aVoid -> {});

// Start looping immediatly.
MGDelay.delay(1000, true, true).subscribe(aVoid -> {});
```