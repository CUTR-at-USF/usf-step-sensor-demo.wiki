This project demonstrates USF's step detection with orientation technology.

*NOTE:* an Android library from USF (not included) is required to build/run this demo.

This technology can be used by any Android app to keep track of movement indoors by tracking the number of steps and the orientation of those steps.  It is an improvement over other methods because it uses recognition of unlabeled "landmarks" to reset accumulated error.

<img src="https://cloud.githubusercontent.com/assets/928045/6529429/a6a879aa-c3f6-11e4-9bfd-c4d45056f714.png" align=right />

![USF Step Sensor Screenshot]()

### Build instructions

Please see the [Readme](https://github.com/CUTR-at-USF/usf-step-sensor-demo#build-setup) for details on how to build this project in Android Studio.

### Technical details

TYPE_STEP_COUNTER values are defined in Android as:

>event.values[0] = the number of steps taken by the user since the last reboot while activated. The value is returned as a float (with the fractional part set to zero).  timestamp of the event is set to the time when the last step for that event was taken.

The Android definition of event.timestamp is unclear (see https://code.google.com/p/android/issues/detail?id=7981).

For the USF sensors, the event.timestamp values is set to the time when the last step for that event was taken, in nanoseconds and as the SystemClock.elapsedRealtimeNanos() value (i.e., elapsed nanoseconds since last boot, including time spent in sleep).  For API levels, less than 17 (Build.VERSION_CODES.JELLY_BEAN_MR1), we use SystemClock.elapsedRealtime(), converted to nanoseconds.

When a listener is first registered, onSensorChanged() will immediately be called with the current step total (which may be 0), so the listener can initialize itself and count the number of steps that happen since initial registration.

Since the USF step counter is implemented in software at the application level, it will be reset whenever the Service collecting the data stops and this class is GC'd.  This MAY be sooner than on reboot.

Since the USF step counter also has an orientation for each step, we add them as elements event.values[1] to event.values[X], where X is the number of samples since the last notification.  So, the total array size is X + 1.

For example, if there are 3 steps taken since the last time that listeners were notified with the total step count of 5:

* Step A, orientation 25
* Step B, orientation 30
* Step C, orientation 45

event.values would contain the following four values:

* values[0] = 8;   // Total step counter since service was started
* values[1] = 25;  // orientation for Step A
* values[2] = 30;  // orientation for Step B
* values[3] = 45;  // orientation for Step C