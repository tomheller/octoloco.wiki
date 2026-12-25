# AI assistants

An assistant you already use can read a pull request first and prepare comments. You check each one, and only you send them.

Octoloco has no AI of its own: no built-in model and no API keys. You connect an assistant from outside, over MCP (Model Context Protocol). It has to run on the same machine and support local MCP servers that are started with a command.

![Comments from an assistant, waiting to be checked](images/review-staged.png)

## Before you connect one

What the assistant reads, code included, goes to whoever runs it. Check that you may use it for that code. It can read every pull request in Octoloco, not only the one you ask about.

| It can | It cannot |
|---|---|
| List your pull requests | Send anything to GitHub |
| Read their description, conversation, checks and changes | See your private notes, unsent comments or unsent summary |
| Read and search the repo as it is in the PR | Change your branches or files |
| Stage comments, and take back those you have not checked | Change or remove comments you have checked |

This is what it can do through Octoloco. What else it may do on your machine is up to the assistant.

## Connect it

1. Open **Settings → AI assistants** and turn on **Let an assistant read and stage comments**. It is off by default.
2. Click **Copy** and add the JSON to your assistant's MCP servers. If it asks for a command instead, use the path in the JSON, with the argument `mcp`.
3. Restart the assistant if it does not show Octoloco.

![The settings for AI assistants](images/settings-assistants.png)

Turn the switch off to stop access at once.

## Ask for a first read

The pull request has to be in Octoloco and its repo [cloned](Repos-and-Worktrees). Then ask, for example:

> Review acme/api#42 with Octoloco and stage your comments.

A link to the pull request works too.

## Check the comments

**Review changes** shows how many comments wait. In the [review view](Reviewing-Changes) they are marked **From … , not checked**. **To check**, or `i`, goes to the next one.

| Choice | What happens |
|---|---|
| Add to review | It is sent with your review |
| Edit | Change it first; saving it adds it to your review |
| Keep private | It becomes a note only you see |
| Delete | It is gone |

**Finish review** leaves out what you have not checked and tells you how many there are. What you add is sent under your name, like any other comment of yours.

An assistant can have up to 50 unchecked comments on a pull request. Its reading does not mark files as viewed or the pull request as reviewed.
