# Evaluation

Our previously established measures of success for our software were as follows:

  - For a song library of 3 selected Japanese songs the user will be able to view each song in all three modes of our application
      - “Just Listen” mode has lyrics with line-by-line translations and a Youtube player
      - “Listen and Learn” mode has the same but with the addition of a randomly generated quiz at an beginner or intermediate level
      - “Play Along” mode includes chords and lyrics, still with the line-by-line translations
  - For a song chosen by a user in any romanized language the APIs will automatically find the YouTube player, lyrics, and translations for the “Just Listen” mode
  - Our software will run on one personal computer

Using these goals as a basis we can evaluate our project to be an overall success.
Our application includes three Japanese language songs that function in the three modes outlined above.
In fact, it runs with 3 available quiz levels rather than just 2 as we originally planned.
We have also incorporated the ability for the user to search for a song which will in turn be displayed in our application through the use of APIs.
While our original goal was to be able to do this in any romanized language we found that it actually works in other languages as well.
However, as far as translations go, our current setup offers only one line of automatic translation due to limitations of our free API.
While this works for our proof of concept, if we instead had the paid version of the API we would expect that it would be a simple fix to get full lyric translations.
Our software is also able to run on any personal computer as long as all of the dependencies are installed, including a configuration file with the API keys which is not available on GitHub.

## Future Work

As the scope of our project was limited to one semester there are many areas for improvement and addition of features.
One of our highest priorities beyond the current scope of our project would be the creation of a mobile application.
We believe that many potential users would want to interact with our application on a mobile device, but we chose to create a web application for the proof of concept of our idea.
Our decision to use the React framework as a basis for this project was with this future goal in mind.
Additionally, we envision the potential for our project to allow the user to interact with songs written in a wide variety of languages.
This would involve creating a library of a lot more high-quality translations in many languages as well as adding the capability to save user-added songs; this would improve the user experience by lessening the time to load songs as well as giving us insight into where we should focus our resources to best meet the needs of our hypothetical users.
Along with additional language support we would also need to generate quizzes for new songs added to our cache.
In our current implementation the pool of words that forms the basis of our quiz content is generated once and stored in a JSON file, and while we could theoretically generate and store new content for a song in an already supported language with minimal change to our existing application we would not be able to do so for a song in a language for which we do not currently have a corresponding vocab list.
