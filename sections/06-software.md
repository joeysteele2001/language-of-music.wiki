# Overview of Software

## Introduction

Cantio is a web app written in Typescript with JSX and React.
Cantio is divided into a front end and a small back end.
The majority of the code implemented is part of the front end, while the back end serves as a means of obtaining lyrics.
The front end user interface is written fully using the React framework.
The user interface is supplemented by a number of utility functions and type definitions to transform and represent all the data the app handles.
The front end obtains its data primarily from two sources: pre-bundled JSON files for "high-quality" translations and chords, and APIs for user-added songs.
The back end is written in Python using the Flask library.
It scrapes lyrics for songs from Genius.

## Design

### Requirements

Running the software requires the following to be installed:

* Python 3.9+
* NPM

The Python backend requires the following dependencies to be installed:

* `flask`
* `flask_cors`
* `bs4`
* `requests`

NPM can automatically install all the (*numerous*) dependencies needed for the front end.

The front end can run on any computer that can run a mainstream web browser.
Loading new songs into the app requires an internet connection.
The software has been tested and run on Mac OS 11.6 using Firefox 95.
It likely can run on Linux and Windows with some slight modifications to commands.

### Frameworks and Major Libraries

The React Javascript framework, in tandem with JSX, is used heavily for our user interface.
React facilitates building user interfaces for the web, automatically rendering and updating the interface as data loads and changes.
The primary building block in React is the *component*.
Components are small, reusable pieces that are composed to build complex interfaces.

JSX is an extension to Javascript that enables building instances of components in a declarative manner similar to HTML.
In short, without JSX, building a simple header element would require the following code:

```js
React.createElement(
  'h1', 
  {className:'title'}, 
  'Hello world'
)
```

The equivalent in JSX is:

```jsx
<h1 className='title'>
  Hello world
</h1>
```

The Typescript language is also exclusively used in the front end.
Typescript is an extension to Javascript that adds a static type checker to the language.
Static type checking helps prevent many common programmer errors that occur due to misunderstanding or misremembering what kinds of data are being used in variables and functions.
Typescript catches type errors before the code has even been run, and can display errors clearly in a text editor or terminal.

### Back End

The back end consists of a Flask server which provides lyrics that are scraped from Genius.
The scraper is implemented using the BeautifulSoup Python library.
The Flask server connects the scraping functionality to the chain of front end functions that obtains the lyrics and translations.

### Front End

The front end contains all of the React components, pre-bundled high-quality songs, and functions for retrieving and transforming data.
All the components (except `App`) are located in the `components` directory.
This is loosely organized by the purpose each component has.
The `Main` component is the base starting point for the rest of the app, rendering the entire page.
Small components in this directory are composed inside larger ones to form a complex nested structure.

Components obtain much of their data by (indirectly) communicating with our backend and APIs.
The `back` directory contains the functions that accomplish this.
These are all `async` functions, which means they do not block the rest of the program from running while they are loading data.
Consequently, these functions don't directly return the information requested---instead, they return a `Promise`, which "promises" to eventually resolve to the data that was requested.
Multiple functions are defined in `back`, both to reduce the complexity of the individual functions, and to enable loading only the data that is needed at a given time.
Upon adding a song to the library, only its metadata is retrieved.
The lyrics and translation are not loaded until the song is opened.

Finally, `util` contains a mixture of type definitions and functions.
The type definitions clearly define (both to the programmer and the Typescript compiler) the kinds of data used throughout the app.
For example, the file `song.ts` contains the following type:

```ts
type SongMetadata = {
    genius: GeniusInfo,
    videoId: string,
    title: string,
    artist?: string,
    thumbnailUrl?: string,
    hq: boolean,
    language: Language,
};
```

This declares that any variable with type `SongMetadata` will be an object containing fields such as `title` and `videoId`.
It also declares that `artist` and `thumbnailUrl` are *optional* fields.
By declaring the type as such, the Typescript compiler will require the programmer to explicitly check if a given song metadata object has an `artist` defined, thereby eliminating potential "undefined" errors that could otherwise appear in the final app.

### Installation and Usage

**Note: these instructions assume you have the software and dependencies specified in [Requirements](requirements).**

To install the front end's dependencies, navigate to `app` in a terminal.
Then run `npm install`.
Wait for everything to install.

Next, you need to generate API keys for Genius, Microsoft Translate, and YouTube.
*We cannot publish API keys on GitHub as they would be abused by code-scanning bots.*
Create a file called `config.ts` in `app/components`.
Paste the following into `config.ts`:

```ts
const config = {
  TRANSLATE_API_KEY: '',
  GENIUS_API_KEY: '',
  YOUTUBE_API_KEY: ''
}
export default config;
```

Now, register for API keys from these services either directly, or through a third-party such as RapidAPI.
Fill in the respective API keys in the empty strings in `config.ts`.

To execute this code, two terminals are used to simultaneously run the front end code and back end code.
Direct both terminals to the `app` folder using the `cd` command.
Then, on one, run `python3 -m flask run`.
On the other, run `npm start`.
To open the app, open the URL specified by NPM (usually [http://localhost:3000](http://localhost:3000)) in your preferred browser.

### Limitations

This app is currently designed to display on larger screens only.
The song library contains only 3 high-quality example songs in Japanese, which would need to be greatly expanded to be an effective learning tool.
Additionally, added songs are currently stored locally and not cached on a server for later uses.
Quizzes and chords are only available for the three example songs.
The app is limited by the free version of the Microsoft Translator Text API, which provides a limited amount of character translations per month; thus, it is set up to only translate the first line of each song.

## Key Functionality

Once open, to use the actual application users can select any song from the song gallery or type in the search bar to add their own.
They should then be greeted with a customizable song page, dependent on the settings in the left sidebar.
There are three available modes titled Just Listen, Listen and Learn, and Play Along, 3 levels for the quizzes, and toggle boxes for chords, side-by-side translations, and auto-start which can be adjusted depending on what a user wants to do.
The YouTube Player for each song page appears at the top and can be played, paused, and scrubbed.
Additionally, the gallery can be filtered by language and by high-quality translations.
The main functionality of this application is to practice another language by listening to songs while seeing the lyrics along with their translations, all in one place.
The Listen and Learn mode additionally offers a quiz to complete once a song is over to test vocabulary in a simple multiple choice format.
Lastly, the application also provides the chords for select songs for musicians to play and sing along with songs, learning pronunciations, and better language comprehension in general through music.

## Examples

When Cantio is first loaded, the song library displays all songs that are loaded (see Figure \ref{fig:songlib}).

![The Song Library page on first load.](images/ex1.png){#fig:songlib}

When a song in the library is clicked, its corresponding song page should appear.
For "Yoru ni Kakeru", this appears as in Figure \ref{fig:yoru-page}.

![Song Page for "Yoru ni Kakeru".](images/ex2.png){#fig:yoru-page}

You can see here that the YouTube Player is available on the top of the page and can be used to control the song playback.
Meanwhile, the lyrics and the side-by-side translation are displayed below.
When the chord toggle is also clicked it then looks like Figure \ref{fig:chords}, providing chords for a musician to play along.

![Song Page with chords enabled.](images/ex3.png){#fig:chords}

Then, when the mode is switched to Listen & Learn and the Take Quiz button is clicked, users are taken to the screen below with a randomized 5-question quiz (shown in Figure \ref{fig:quiz}).
Answer choices either flash green if correct (Figure \ref{fig:quiz-correct}), or red if incorrect (Figure \ref{fig:quiz-wrong}) and users attempt the question until they get it right.

![Song Page in Quiz mode.](images/ex4.png){#fig:quiz}

![Quiz Page upon choosing a correct answer.](images/ex5.png){#fig:quiz-correct}

![Quiz Page upon choosing an incorrect answer.](images/ex6.png){#fig:quiz-wrong}

To add any song to the song library, users type the name of the song in the search bar (see Figure \ref{fig:searchbar}).
While the app is searching for the song, a loading icon is displayed in its place until the song is populated into the library (see Figures \ref{fig:searching}, \ref{fig:found}).

![Adding a song to the library with the search bar.](images/ex7.png){#fig:searchbar}

![Searching for a new song.](images/ex8.png){#fig:searching}

![The new song has been found and loaded. Note that we cannot detect language automatically, so its language is marked as "unknown".](images/ex9.png){#fig:found}
