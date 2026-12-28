# overwatchslackbot

A Slack bot that decides who plays which hero in Overwatch, so your group doesn't have to argue about it.

[Overwatch](https://overwatch.blizzard.com/) is an online shooter where teams of players each pick a character, called a hero. Every hero has one of three roles: tanks protect the team, damage heroes do most of the attacking, and supports heal. A team without a tank or a support usually struggles.

This bot was made for a group of friends who organized their games in Slack, the team chat app. Someone typed `/overwatchme` in a channel, and the bot replied with a random hero for each player. It made sure the team had a workable mix of roles, and it opened every reply with a DJ Khaled quote, just for fun.

The bot dates from 2018, before the meta (the community's agreed best way to play) took over. Back then, Overwatch let a team pick any mix of heroes, so keeping the roles balanced was up to the players. In 2019 the game added [Role Queue](https://overwatch.blizzard.com/en-us/news/23060961/introducing-role-queue/), which enforces balanced teams itself: two tanks, two damage heroes and two supports.

**This project is retired.** It is no longer maintained. The hero list stops at Ashe, who was new at the time.

## Usage

| Command | Result |
| --- | --- |
| `/overwatchme` | A team of six, listed as Player 1 to Player 6 |
| `/overwatchme 4` | A team of four |
| `/overwatchme ben,kristen,bill` | A hero for each named player |

Every team has one or two tanks and one or two supports. The other players get damage heroes, and no hero is picked twice.

It is meant for groups of two to six. The bot reshuffles until a team fits those limits, so a single player never gets a result and a large group may not either.

## How it works

The bot runs as an AWS Lambda function behind an HTTP endpoint that Slack calls.

- `aws/Lambda.java` handles the request.
- `parser/SlackParser.java` reads the slash command and builds the reply.
- `engine/Engine.java` holds the hero list and picks the team.
- `engine/DJQuote.java` holds the quotes.

The code doesn't check that a request really came from Slack, so add [request signing](https://docs.slack.dev/authentication/verifying-requests-from-slack/) before you reuse it.

## Building

You need Java 8 and Maven.

```
mvn package
```

This creates `target/overwatchslackbot-1.0.jar`. The Lambda handler is `com.ten31f.overwatch.aws.Lambda::handleRequest`.

`application.properties` is left over from an earlier version and isn't used.
