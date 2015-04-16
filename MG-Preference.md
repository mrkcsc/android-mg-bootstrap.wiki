#### Configuration

*Initialize the preferences utility in your [Application](http://developer.android.com/reference/android/app/Application.html) class:*

```java

class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        
        MGPreference.getConfig().init(this);
    }
}
```

#### Usage

*Create an `MGPreference` object typed to an object of your choosing - provide a unique `String` identifier for look-ups.*

*Note:  You can make the variable `final` and `static` if you choose because the look-up is done by key.*

```java
// You can back primitive class wrappers.
MGPreference<Integer> prefSimple = 
    MGPreference.create("INTEGER_PREFERENCE");

// You can back classes that use generics.
MGPreference<Map<String, List<String>>> prefMap = 
    MGPreference.create("MAP_PREFERENCE");

// You can back complex objects.
MGPreference<MGRestClientErrorModel> prefComplex = 
    MGPreference.create("OBJECT_PREFERENCE");
```

*Once you variable is `declared`, get and/or set its value as needed.  Get will return null if no value has been previously set.*

```java

// Get
int value = prefSimple.get();

// Set
prefSimple.set(100);

// Clear
preference0.clear();

```

*Create an [RxJava](https://github.com/ReactiveX/RxJava) enabled version of a preference as follows:*

```java
// Create like a normal preference object.
MGPreferenceRx<Object> test = MGPreferenceRx.create("Object");

// Optionally provide a default value, otherwise default is null.
MGPreferenceRx<Object> test = MGPreferenceRx.create("Object", new Object());

// Final overload specifies if this preference should be cached to disk.
MGPreferenceRx<Object> test = MGPreferenceRx.create("Object", new Object(), false);
```

*Usage of `MGPreferenceRx` as follows:*

```java
// Subscribe to updates.
test.get().subscribe(object -> { });

// Subscribe overload to not emit null values.
test.get(false).subscribe(object -> {});

// Fetch the latest value synchronously.
Object object = test.getBlocking();

// Set value.
test.set(new Object());
```

#### Intended Usage

*Todo:*

### Examples

*Todo:*