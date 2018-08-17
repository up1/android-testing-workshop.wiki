### Customer Matcher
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