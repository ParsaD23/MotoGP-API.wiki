## Constructor

In order to read the data define and initialize a new variable of `MotoGPData`:

```java
MotoGPData data = new MotoGPData();
```

## Methods

### Session results' methods

```java
List<RiderSession> getSessionResults(Category category, int year, String raceCode, Session session);
List<RiderSession> getSessionResults(Category category, int year, int raceNumber, Session session);
```

**Parameters**
| Parameter    | Type       | Description          | Example        |
|:------------:|:----------:| -------------------- |:--------------:|
| `category`   | `Category` | Category | `Category.MotoGP` |
| `year`       | `int`      | Season's year | `2019`            |
| `raceCode`   | `String`   | Race code: check [Motorsport Stats](https://results.motorsportstats.com/series/motogp/) for the correct one | `QAT`        |
| `raceNumber` | `int`      | Race number: starts from `1` | `1`        |
| `session`    | `Session`  | Session | `Session.RACE`        |



List<RiderStandings> getRidersStandings(...);
List<ConstructorStandings> getConstructorsStandings(...);
List<TeamStandings> getTeamsStandings(...);
```

Before using the `getResultsByRaceNumber()` method, read the `RaceCode` enum class to select the correct raceCode or check the [Motorsport Stats](https://results.motorsportstats.com/series/motogp/) website.

***Example:***

```java
List<RiderOnlineData> race = data.getResultsByRaceNumber(Category.MotoGP, 2019, 1, Session.RACE);
List<RiderOnlineData> qp2 = data.getResultsByRaceCode(Category.MotoGP, 2019, RaceCode.QAT, Session.QP2)
List<RiderStandingsData> standings = data.getChampionshipStandings(Category.MotoGP, 2019);
```
