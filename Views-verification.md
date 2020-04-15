```java
    /** Name verification */
    private boolean verifyFirstName() {
        EditText editTextName = findViewById(R.id.editTextName);
        name = editTextName.getText().toString().trim();
        if ((str != null) && (!str.equals(""))
                && (str.matches("^[a-zA-Z]*$")))
            return true;
        editTextName.setError("Invalid name");
        return false;
    }
```
```java
    /** Birthday verification */
    private boolean isBirthday() {
        EditText editTextBirthday = findViewById(R.id.editTextBirthday);
        birthday = editTextBirthday.getText().toString().trim();

        boolean result = true;
        try {
            SimpleDateFormat format = new SimpleDateFormat("MM/dd/yyyy");
            format.setLenient(false);

            Calendar calBirthday = Calendar.getInstance();
            calBirthday.setTime(format.parse(birthday));

            Calendar calToday = Calendar.getInstance();
            calToday.setTime(new Date());

            int age = calToday.get(Calendar.YEAR) - calBirthday.get(Calendar.YEAR);
            if (calBirthday.get(Calendar.MONTH) > calToday.get(Calendar.MONTH) ||
                    (calBirthday.get(Calendar.MONTH) == calToday.get(Calendar.MONTH)
                            && calBirthday.get(Calendar.DATE) > calToday.get(Calendar.DATE))) {
                age--;
            }
            if (age < 0)
                result = false;
        } catch (ParseException e) {
            result = false;
        }
        if (!result)
            editTextBirthday.setError(getString(R.string.invalid_birthday));

        return result;
    }
```