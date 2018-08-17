## https://goo.gl/w7uh88

### 1. Add dependencies in /app/buils.gradle
```
androidTestImplementation 'com.android.support.test:runner:1.0.2'
androidTestImplementation 'com.android.support.test:rules:1.0.2'
androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
androidTestImplementation 'com.android.support.test.espresso:espresso-contrib:3.0.2'
androidTestImplementation 'com.android.support.test.espresso:espresso-intents:3.0.2'
```

### 2. Customer Matcher
```
private Matcher<View> withItemText(final String input) {
        return new TypeSafeMatcher<View>() {
            @Override
            protected boolean matchesSafely(View item) {
                return allOf(
                        isDescendantOfA(
                                isAssignableFrom(RecyclerView.class)),
                withText(input)).matches(item);
            }

            @Override
            public void describeTo(Description description) {
                description
                        .appendText("is isDescendantOfA RV with text "+ input);
            }
        };
    }
```