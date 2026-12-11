---
title: 'How to Auto-Color-Code Google Calendar Events'
description: 'I kept overlooking Google Calendar’s color coding, which made things confusing, and I also wanted to run a lightweight Qwen model on a RaspberryPi.'
pubDate: '2026-12-03'
tags: ["Google Cloud", "LLM", "Python", "Linux", "SSH"]
type: 'project'
---

![Google Calendar events being color-coded automatically](/calendar-ai.gif)

## The Problem
My Google Calendar looks like a rainbow, with all kinds of colors and absolutely no structure. I always try to color-code different categories of events consistently, but to be honest, it never really worked out.

But I am a person who relies on the calendar, and life gets way easier if everything is understandable at first sight. So I need some kind of automation for this. My first idea was to connect Google Calendar to the Claude API. However, I don't really like the idea of burning even more tokens on such a simple task. Besides that, my Raspberry Pi deserves a better purpose than just collecting dust.

Furthermore, I heard about the lightweight Qwen models, which gained popularity at the beginning of the year, so I also wanted to build something with them and test them.

## Considerations

Before diving into implementation, though, it's worth taking a closer look at the hardware available. So, let's SSH into the Raspberry Pi and see what we're working with.

```
ssh username@raspberrypi.local
```

The bottleneck will be the amount of RAM that's available to load the model into, so let's have a look at that.

```
free -h

               total        used        free      shared  buff/cache   available
Mem:           3.7Gi       501Mi       2.7Gi        26Mi       657Mi       3.2Gi
Swap:          511Mi          0B       511Mi
```

So there is roughly 2.7 GiB of free, unused RAM we can rely on.

With that in mind, let's have a look at the models from the 3.5 generation (the 3.6 and newer releases are too big).

| Model | Approx. size |
|---|---|
| Qwen3.5-0.8B | ~0.6 GB |
| Qwen3.5-2B | ~1.3–1.5 GB |
| Qwen3.5-4B | ~2.6–2.8 GB |
| Qwen3.5-9B and up | 5.5 GB+ |


So the Qwen3.5-2B model looks like the best choice, so that's where we will start.


## Configuring Raspberry Pi

The next step is to set up the infrastructure on the Raspberry Pi.

Update the system first:

```
sudo apt update && sudo apt upgrade -y
```

Then install Ollama:

```
curl -fsSL https://ollama.com/install.sh | sh
```

Check that the installation was successful:

```
ollama --version
```

Now download Qwen3.5-2B:

```
ollama run qwen3.5:2b
```

Test your model by asking a quick question in the terminal.

## Python script to talk with the Google API

The work of listening to and changing the calendar will be implemented by a Python script that, on one side, interacts with the API and, on the other side, builds the prompt for the LLM.

Now we need some rules after which the model will categorize the events. For that, I created a directory `~/calendar-ai` in which the rules are stored in a `categories.json` file. I also added a description and keywords section that helps to create a more specific prompt for the model, especially when an event title is vague.

### How I implemented the functionalities

Every `POLL_INTERVAL` seconds, the script fetches all events in the primary Google Calendar from now until `LOOKAHEAD_DAYS` ahead. Each event that has a title but no color yet is sorted into a category from `categories.json`.

The categorization works in two steps. First, keywords are matched against the title and description of each category. If there is a match, we get a cheap and fast categorization. If there is no match, the title is sent to the LLM.

A JSON schema with an enum limits the model's answer to one of the configured categories or "other", and temperature 0 makes the result repeatable. For events in a real category, only the colorId is updated. "other" events are left unchanged.

Events that already have a color (set by hand or by this script) are never touched, so manual choices are kept.

Errors (network, Google API, Ollama) are logged and the loop keeps running. Google authentication uses `credentials.json` (the OAuth client from Google Cloud) for the first login and stores the resulting access and refresh tokens in `token.json` for later runs. `categories.json` is read once at startup, so restart the script (or the systemd service) after editing it.


## Connect Calendar with LLM

Now that we have the LLM and the Python infrastructure to talk to the Google Calendar API, we need to connect the components.

### Create a Google Cloud project
- Open Google Cloud Console.
- Sign in with the same Google account that owns your calendar.
- Create a new project.
- Give it a name, for example Calendar AI.

### Enable Google Calendar API
- Open Google Calendar API.
- Make sure your new project is selected.
- Click Enable.

### Configure OAuth consent screen
- Open Google Auth Platform.
- Configure the application.
- Choose an application name, for example Calendar AI.
- Select External if you're using a normal personal Google account.
- Add your email address as a test user if the app is in Testing mode.
- Save.

### Create OAuth credentials
- Open OAuth Clients.
- Click Create Client.
- Choose Desktop app as the application type.
- Name it Calendar AI Desktop.
- Click Create.
- Download the JSON file.
- Rename the downloaded JSON file to `credentials.json` and add it to the directory `~/calendar-ai`.


## Testing

To start the application automatically and restart it after a crash or reboot, I set up a `systemd` service for the Calendar AI application.

I use

```
journalctl -u calendar-ai -f
```

to look at my log output after adding some events to test the functionality. The output looks promising:

```
Dec 03 13:41:31 raspberrypi systemd[1]: Started calendar-ai.service - Calendar AI color coder.
Dec 03 13:41:32 raspberrypi python[5082]: Connected. Model: qwen3.5:2b
Dec 03 13:43:35 raspberrypi python[5082]: 'curling' -> sport, decision by: (model)
Dec 03 13:44:36 raspberrypi python[5082]: 'IBM' -> work, decision by: (keyword)
Dec 03 13:46:37 raspberrypi python[5082]: 'running dinner john+lilly' -> sport, decision by: (keyword)
```

## Evaluation

As we can see, it works well. The basic functionality is there, and it will be very convenient to use in everyday life.

However, if we take a closer look at "running dinner", we can see that keyword matching led to a misclassification. This is an edge case caused by the keyword-based approach. For now, I think this is a rare occurrence. I'll keep an eye on it and adjust the functionality based on my experience with this new feature.

And actually, I'm not too unhappy about being told that dinner, actually is sport!

It was a fun, informative, and genuinely helpful side project.
