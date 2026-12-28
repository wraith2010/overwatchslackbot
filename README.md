# overwatchslackbot

A Slack slash command that picks a random Overwatch team for your group and posts it to the channel with a DJ Khaled quote.

**This project is retired.** It was written in 2018 and is no longer maintained. The hero list stops at Ashe.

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
