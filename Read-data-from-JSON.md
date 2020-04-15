In folder `app` create new folder `assets` and add your json file inside this folder (source_file.json).
```java
    /** Load data from json file */
    private String loadJSONFromAsset() {
        String json = null;
        try {
            String FILE = getString("source_file.json");
            InputStream is = this.getAssets().open(FILE);
            int size = is.available();
            byte[] buffer = new byte[size];
            is.read(buffer);
            is.close();
            json = new String(buffer, "UTF-8");
        } catch (IOException ex) {
            ex.printStackTrace();
            return null;
        }
        return json;
    }
```

Create classes for storage json information. I created: 
- [Quiz](https://github.com/MargaritaOstrovskaia/AndroidBasics---Quiz-App/blob/master/QuizApp/app/src/main/java/com/ostrov/quizapp/Quiz.java)
- [Topic](https://github.com/MargaritaOstrovskaia/AndroidBasics---Quiz-App/blob/master/QuizApp/app/src/main/java/com/ostrov/quizapp/Topic.java)
- [Question](https://github.com/MargaritaOstrovskaia/AndroidBasics---Quiz-App/blob/master/QuizApp/app/src/main/java/com/ostrov/quizapp/Question.java)

And remember add dependencies in `build.gradle(Module: app)` for json:
```
    // json
    implementation 'com.fasterxml.jackson.core:jackson-databind:2.8.5'
    implementation 'com.fasterxml.jackson.core:jackson-core:2.8.5'
    implementation 'com.fasterxml.jackson.core:jackson-annotations:2.8.5'
```

Put data in your class:
```java
    String json = loadJSONFromAsset();
    ObjectMapper objectMapper = new ObjectMapper();
    Quiz quiz = objectMapper.readValue(json, Quiz.class);
```