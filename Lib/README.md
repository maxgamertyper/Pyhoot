# Pyhoot

**Pyhoot** is an experimental Python library developed to explore Kahoot!'s client-server architecture and communication protocols.

**Project Status:** Pyhoot is no longer actively developed. The project is currently maintained as an archived educational and research project, and its functionality and documentation may be outdated.

Originally created as a personal software engineering project, Pyhoot provides an opportunity to investigate WebSocket communication, event-driven programming, reverse engineering, and the structure of interactive quiz applications.

The project focuses on understanding how clients communicate with servers and developing reusable Python abstractions for interacting with game sessions.

**Pyhoot is primarily intended for educational purposes, experimentation, and software development.** It serves as a practical exploration of networking, protocol analysis, and application security.

This is an independent, unofficial project and is not affiliated with or endorsed by Kahoot!.

## Project Information

- **Language:** Python
- **Communication:** WebSockets
- **Primary focus:** Client-server communication and protocol exploration
- **Package:** [PyPI – Pyhoot](https://pypi.org/project/Pyhoot/)
- **Source:** [GitHub Repository](https://github.com/maxgamertyper/Pyhoot)

[![Downloads](https://static.pepy.tech/badge/pyhoot)](https://pepy.tech/project/pyhoot)
[![Weekly Downloads](https://static.pepy.tech/badge/pyhoot/week)](https://pepy.tech/project/pyhoot)

## Project Status

Pyhoot's development has primarily been focused on experimentation and learning. Its documentation and functionality reflect the state of the project during its original development.

Some functionality and observations documented here are historical and may no longer work as originally described. The project is maintained as an educational and archival reference rather than a representation of currently verified Kahoot! behavior.

## Installation

Pyhoot can be installed through pip:

```bash
pip install Pyhoot
```

Alternatively, visit the [PyPI project page](https://pypi.org/project/Pyhoot/).

## Project Statistics

Package download statistics are available through [PePy](https://www.pepy.tech/projects/pyhoot).

---

# Development History and Roadmap

The following plans were recorded during the original development of Pyhoot. They are retained for historical reference and should not be interpreted as an active development schedule.

### V1.5

- V1.5.0: Add game hosting functionality.
- V1.5.1: Add game locking functionality.
- V1.5.2: Add question skipping and additional functionality.

### V1.6

- Add course support.

### V1.6+

Additional ideas considered during development:

- Proxy support.
- Answer retrieval.
- Additional connection types.
- Support for additional game modes.
- Game creation functionality.
- Potential integration with the K!AntiBot extension.

---

# Documentation

The following documentation describes the original Pyhoot client implementation, primarily from `client.py`.

Some functionality is included for historical completeness and may differ from current platform behavior.

## Core Classes

### `Player()`

The primary client class used to establish a connection and interact with a Kahoot! game session.

### `BaseClient()`

The underlying client implementation. Primarily useful when developing custom functionality or extending the original client behavior.

## BaseClient Class Functions

- **`Pong()`**: Handles WebSocket heartbeat acknowledgments. Enabled by default.
- **`Time()`**: Returns the current timestamp in milliseconds using `time.time() * 1000`.
- **`Kill()`**: Terminates the WebSocket thread.
- **`Close()`**: Closes the WebSocket connection and associated thread.
- **`EventListenerDecorator`**: Decorator used to register event listener functions.

### Event Listener Example

```python
@bot.EventListener(Ltype="Handshake1")
def hand1(data):
    print(f"handshake1 {data}")
```

- **`FindGame(pin: str)`**: Checks whether a game associated with the supplied PIN is running. Returns `True` if found and `False` otherwise.

Additional internal functions are used to manage client operations and communication.

---

## Player Class

### Properties

- **`AuthBruteForce: bool`**: Historical authentication-testing setting. Originally intended to control automated handling of the two-step join authentication process. Default: `False`.
- **`RandomText: str`**: Text used when `RandomAnswer()` encounters a text-based question. Default: `"Hello, I am a bot and can not answer this question"`.
- **`CloseAfterDisconnect: bool`**: Determines whether the WebSocket connection should close automatically after a player disconnects. Default: `False`.

### General Functions

- **`Start(gamepin: str)`**: Establishes the WebSocket connection associated with the supplied game PIN.

### Joining Functions

- **`Join(name: str, quizuuid: str, profile: str, teammembers: list)`**: Handles joining a game session.

  Arguments:
  - `name`: Player or team name.
  - `quizuuid`: Quiz UUID.
  - `profile`: Optional profile generated through `GenerateProfile()`.
  - `teammembers`: List of team members. If empty, the joining player's name is used.

- **`JoinCrash(name: str)`**: Historical function associated with a game-joining vulnerability identified during development.

- **`TeamJoinCrash(name: str)`**: Historical function associated with a game-joining vulnerability involving team game modes.

The two historical functions above are documented for completeness and are not recommended for normal client development.

### Profile Functions

- **`GenerateProfile(avatar: str, cosmetic: str)`**: Generates a profile string using an avatar and cosmetic item. The generated value can subsequently be passed to `UpdateProfile()`.

  Some event-specific avatars and cosmetics may appear in the available lists without being supported by the platform. These are very likely heavily out of date due to the difference between Kahoot! at the V1.4.2 release and now.

#### Available Characters

```python
Characters = [
    'SCARECROW', 'MUMMY', 'ZOMBIE', 'WOODCHUCK',
    'MOOSE', 'DOG', 'CAT', 'MOUSE', 'RABBIT',
    'FOX', 'WOLF', 'RACCOON', 'PANDA', 'FROG',
    'OWL', 'CHICKEN', 'TURKEY', 'PENGUIN',
    'POLAR_BEAR', 'CAMEL', 'TIGER', 'KOALA',
    'KANGAROO', 'HORSE', 'DRAGON', 'UNICORN',
    'MONSTER', 'FAUN', 'BRAIN', 'SKELETON',
    'PLANET_EARTH'
]
```

#### Available Cosmetics

```python
Cosmetics = [
    'PUMPKIN_HAT', 'FRANKENSTEIN_HAT', 'SUNGLASSES',
    'BASEBALL_CAP', 'FLOWER_CROWN', "KING'S_CROWN",
    'VIKING_HELMET', 'GRADUATION_CAP', 'COWBOY_HAT',
    'WITCH_HAT', 'HEADPHONES', 'HEARTS',
    'HEART-SHAPED_SUNGLASSES', 'SAFETY_GOGGLES',
    'HARD_HAT', 'SAFARI_HAT', 'TRAPPER_HAT',
    'BEANIE', 'EYE_PATCH', 'SCARF', 'MONOCLE',
    'POWDERED_WIG', 'EINSTEIN_WIG', 'POMPADOUR_HAIR',
    'NERD_GLASSES', 'TOP_HAT', 'PILOT_CAP',
    'PARTY_HAT', 'DRAGON_MASK', 'MUSTACHE',
    'PACIFIER', 'PANCAKE_HAT', 'ICE_CREAM_CONE_HAT',
    'RAINBOW_GLASSES', 'SKI_GOGGLES',
    'FOOTBALL_HELMET', 'ASTRONAUT_HELMET'
]
```

- **`UpdateProfile(profile: str)`**: Updates the player's profile using a profile string generated by `GenerateProfile()`.

- **`ProfileCrash()`**: Historical function associated with a profile-update vulnerability identified during development.

### Answer Functions

- **`SubmitAnswer(answer, delay: int = 0)`**: Submits an answer to the current question.

  Arguments:
  - `answer`: Answer selection. Numeric values `0`, `1`, `2`, and `3` correspond to red, blue, yellow, and green, respectively. Color names can also be supplied.
  - `delay`: Optional delay before submitting the answer.

- **`AnswerCrash()`**: Historical function associated with an answer-submission vulnerability.

- **`RandomAnswer(delay: int = 0)`**: Selects and submits a randomized answer. The optional delay controls the time before submission.

  This function was originally designed to demonstrate automated interaction with different question types and can be called from a `QuestionStarted` event listener.

### Brainstorm Functions

These functions provide support for Kahoot!'s brainstorming question format.

- **`FinishBrainstorming()`**: Notifies the game that the brainstorming submission process is complete.

- **`BrainstormVote(vote: bool, OptionID: int)`**: Handles a vote for a brainstorming candidate identified by its option ID.

  Option IDs are provided through the `BrainstormVoting` listener or stored in `bot.BrainstormCandidates`.

- **`RandomBrainstormVote(delay: int = 0.5)`**: Generates a randomized brainstorming vote. The optional delay defaults to `0.5` seconds.

### Authentication and Two-Step Join

The following functions document the original authentication implementation.

- **`BruteAuth()`**: Historical authentication-testing functionality.
- **`AnswerAuth(sequence)`**: Handles submission of an authentication sequence.

  The original implementation expected a sequence of values between `0` and `3`, represented as a list or an object convertible to one.

These functions are retained as part of the project's historical API documentation.

### Other Functions

- **`Disconnect()`**: Disconnects the player from the current game session.
- **Any function available in `BaseClient`**: The `Player` class also inherits functionality from `BaseClient`.

---

# Listener Functions

Pyhoot uses event listeners to expose information received through the WebSocket connection.

Listener functions can be registered using the `EventListener` decorator.

## Connection and Session Events

### `Heartbeat`

Triggered when a heartbeat is received. Returns the heartbeat count and handles the corresponding heartbeat acknowledgment.

### `Handshake1`

Triggered when the first handshake receives a response. Returns `True` upon successful completion.

### `Handshake2`

Triggered when the second handshake receives a response. Returns `True` upon successful completion.

### `ProfileUpdated`

Returns `True` if the profile update was successful and `False` otherwise.

### `Disconnected`

Triggered when the player disconnects. Returns a dictionary containing the disconnection reason.

Known reasons include:

```python
{"Reason": "Host Kicked Player"}
{"Reason": "Host Left the Game"}
{"Reason": "Player Left"}
```

Unknown disconnection reasons are returned in the following format:

```python
{
    "Reason": data,
    "Report": "This is an unknown disconnect, please report this and what happened"
}
```

Here, `data` contains the associated WebSocket information.

If an unexpected disconnection occurs, an issue can be submitted with the returned information and relevant context.

## Question Events

### `QuestionStarted`

Triggered when a question begins. Returns information about the question, including its type, number, available answer choices, and any associated question-specific data.

Example structure:

```python
{
    "QuestionType": "...",
    "QuestionNumber": "...",
    "QuizQuestionCount": "...",
    "QuestionTime": "...",
    "NumberOfChoices": "...",

    "SliderData": None,

    "BrainstormData": None,

    "DropPinData": None,

    "ScaleData": None
}
```

The question-specific fields depend on the question type.

**SliderData**

Present for slider questions.

```python
{
    "Unit": "...",
    "Minimum": "...",
    "Maximum": "...",
    "Step": "..."
}
```

**BrainstormData**

Present for brainstorming questions.

```python
{
    "NumberOfAnswers": "...",
    "MaximumAnswerLength": "..."
}
```

**DropPinData**

Present for `drop_pin` and `pin_it` questions.

```python
{
    "VideoData": "...",
    "ImageURL": "...",
    "ImageData": "...",
    "Media": "..."
}
```

**ScaleData**

Present for scale questions.

```python
{
    "Start": "...",
    "End": "...",
    "LabelType": "...",
    "ScaleType": "..."
}
```

The original implementation uses `None` for question-specific data that does not apply to the current question.

### `QuestionEnded`

Triggered when a question ends. Returns information about the player's answer, scoring, and leaderboard position.

```python
{
    "Correct": True,
    "CorrectAnswer": [0, 1, 2, 3],
    "LeaderboardRank": 1,
    "LeaderboardScore": 0,

    "PointsData": {
        "PointsWithBonuses": 0,
        "QuestionPoints": 0
    },

    "AnswerStreak": 0,
    "EndedQuestion": 1,

    "NemesisData": None
}
```

`CorrectAnswer` can contain one answer or a list of answers, depending on the question type.

`NemesisData` is `None` when the player is in first place or is the only player. Otherwise, it contains information about the competing player.

```python
{
    "NemesisName": "...",
    "NemesisScore": 0
}
```

### `QuizStarted`

Triggered when a quiz begins. Returns the number of questions and additional information about each question.

```python
{
    "QuestionCount": 0
}
```

Question information is stored separately:

```python
QuestionData = {
    "type": QuestionType,
    "PointType": PointType
}
```

`PointType` can be:

- `None`
- `Standard`
- `Double`

`QuestionType` identifies the question format, such as `quiz`, `jumble`, or `true or false`.

Each question is stored using a key corresponding to its question number, such as `Question1`.

The first question also contains an additional `media` key.

### `QuizEnded`

Triggered when a quiz ends. Returns information about the final player statistics and quiz metadata.

```python
{
    "Rank": 1,
    "MedalType": None,
    "QuizName": "...",
    "QuizId": "...",
    "IsNonPointQuiz": False,
    "OrganizationId": "...",
    "PrimaryUsage": "...",

    "QuizCoverData": {
        "QuizCoverAltText": "...",
        "QuizCoverType": "...",
        "QuizCoverOrigin": "...",
        "QuizCoverSize": (0, 0)
    },

    "PlayerStatistics": {
        "IncorrectAnswers": 0,
        "CorrectAnswers": 0,
        "TotalScore": 0
    }
}
```

`MedalType` is `None` when the player finishes outside the top three positions.

### `UnknownMessage`

Exposes the underlying WebSocket message for events that do not have a dedicated listener.

This is primarily intended for protocol exploration and debugging.

## Joining Events

### `Joined`

Triggered when the player successfully joins a game.

Returns `True` upon success or an error object when joining fails.

Known error examples:

```python
{"Error": "Duplicate name"}
{"Error": "Game Locked"}
```

### `AuthReset`

Returns `True` when the authentication state is reset.

### `AuthCorrect`

Returns `True` when authentication is successful.

### `AuthIncorrect`

Returns `False` when authentication is unsuccessful.

### `AuthLogin`

Returns `True` once authentication is complete and the player has successfully registered in the game.

### `BrainstormVoting`

Triggered when brainstorming voting begins.

Returns a list of available candidates, which is also stored in `bot.BrainstormCandidates`.

Example structure:

```python
[
    {
        "id": int,
        "answers": [
            {"text": str}
        ]
    }
]
```

An `answers` list can contain multiple entries when answers have been grouped together.

## Team Events

### `TeamCreated`

Triggered when a team is created.

Returns the team name in team mode or the player name in standard mode.

```python
{
    "TeamName": "my team"
}
```

### `TeamJoined`

Triggered when the team has completed the joining process.

Returns the team members:

```python
{
    "TeamMembers": [...]
}
```

### `TeamTalk`

Triggered when a team discussion begins.

Returns information about the current team discussion:

```python
{
    "QuestionIndex": 0,
    "QuestionType": "...",
    "TeamTalkDuration": 0
}
```

---

# Historical Security Research

This section documents security-related behaviors and unexpected application responses identified during the original development of Pyhoot.

These observations were part of the project's exploration of client-server communication, application validation, and protocol behavior.

The findings are retained as an archival record of the project's development. They are not intended as instructions for disrupting services or interfering with other users.

The documented behaviors may have since been addressed by Kahoot! and should not be assumed to remain reproducible.

### Previously Identified Behaviors

**Severe observations**
- Unexpected behavior associated with game lobby stability.

**Additional observations**
- Inconsistent player-name length validation.
- Differences between client-side name generation and server-side validation.

**Other observations**
- Unexpected lobby creation behavior.
- Profile updates being accepted during an active game session.

These findings reflect observations made during the original development of Pyhoot. Their current status has not been independently verified.

---

# Changelog

The following changelog preserves the original development history of Pyhoot.

### V1.0

Initial release!

- Added the ability to connect to classic game modes.
- Implemented quiz-type question answering.
- Established WebSocket connections.
- Added support for interpreting game events.

### V1.1

- Added support for all question types in `RandomAnswer()` and `SubmitAnswer()`.

### V1.2

- Fixed `UpdateProfile()` functionality.
- Added historical game-lobby testing functionality.
- Added support for the original two-step authentication research.

### V1.2.1

- Updated GitHub files to enable automatic releases to PyPI after identifying issues with the V1.2 release.

### V1.2.2

- Removed leftover debug print statements from V1.2.1.

### V1.3.0

- Improved code readability and organization.
- Updated listener output formats for:
  - `AuthReset`
  - `AuthCorrect`
  - `AuthIncorrect`
  - `Disconnected`
- Standardized disconnection information into a dictionary containing the reason.
- Added additional information for unknown disconnection events.

### V1.3.1

- Expanded the README to include information previously stored in the `info` directory.
- Removed the separate `info` directory.
- Added documentation for the previously undocumented functionality.
- Updated listener documentation with additional information.

### V1.3.2

- Added brainstorming voting support.
- Added the following functions:
  - `RandomBrainstormVote(delay: int = 0.5)`
  - `BrainstormVote(vote: bool, OptionID: int)`
  - `FinishBrainstorming()`
- Added the `BrainstormVoting` listener.
- Added `QuestionType` to the `QuestionStarted` listener.
- Updated the profile generator with additional characters and cosmetics.
- Added automation for updating the profile lists.
- Updated documentation to reflect the new functionality.

### V1.3.3

- Updated the original authentication implementation.
- Added the following functions:
  - `BruteAuth()`
  - `AnswerAuth(sequence)`
- Added the `AuthLogin` listener.
- Added additional information to joining results, including game-lock status.
- Updated documentation to reflect the new functionality.

### V1.4.0

- Renamed functions and listeners to use consistent CamelCase naming.
- Examples:
  - `profile_generator` → `GenerateProfile`
  - `random_answer` → `RandomAnswer`
- Updated documentation to reflect the new naming conventions.

### V1.4.1

Added additional team functionality.

**New listener functions:**
- `TeamTalk`
- `TeamCreated`
- `TeamJoined`

**Additional functions:**
- `TeamJoinCrash`
- `JoinVerify`
- `FinishTeamJoin`

**Removed functions:**
- `DataFactory`
- `PacketFactory`

Updated documentation to reflect the changes.

### V1.4.2

- Added support for slider questions.
- Added support for NPS slider questions.
- Added support for Pin It questions.
- Updated available cosmetics and characters.
- Renamed `Player` class arguments to use CamelCase.
- Implemented `CloseAfterDisconnect`.

**Exceptions:**

- Added `UnknownQuestionType`, which is raised when an unsupported or previously unidentified question type is encountered.

If this exception occurs unexpectedly, consider submitting an issue with the relevant context.

---

# Contributing and Issues

If you encounter unexpected behavior, documentation inaccuracies, or compatibility issues, feel free to open an issue on the [GitHub repository](https://github.com/maxgamertyper/Pyhoot).

Reports containing relevant error messages, WebSocket information, and reproduction context are particularly helpful.

Contributions and suggestions related to documentation, code quality, networking, and educational applications are welcome.
