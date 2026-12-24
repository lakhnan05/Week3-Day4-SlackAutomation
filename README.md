# Slack Recipe Assistant Automation

This project contains an n8n workflow that listens for user messages in a Slack channel, sends the message text to an OpenAI chat model as a recipe request, and posts the ingredient list back to Slack.

The workflow is exported in [Slack Automation.json](Slack%20Automation.json).

## Workflow

1. **Slack Trigger** listens for messages in a configured Slack channel.
2. **Filter** excludes bot messages and events with a subtype.
3. **Edit Fields** trims the Slack message and prepares `recipe_name`, `channel_id`, `user_id`, and `thread_ts`.
4. **Basic LLM Chain** asks the model for a concise, Slack-friendly ingredient list.
5. **OpenAI Chat Model** supplies `gpt-4.1-mini` to the chain.
6. **Send a message** posts the response to the configured Slack channel.

```mermaid
flowchart LR
    A[Slack message] --> B[Slack Trigger]
    B --> C[Filter]
    C --> D[Edit Fields]
    D --> E[Basic LLM Chain]
    E --> F[OpenAI Chat Model]
    E --> G[Send a message]
    G --> H[Slack channel]
```

The exported Slack trigger and send-message nodes use channel ID `C0CVA2RP2P7`. Replace this value in both nodes when using another channel. The workflow currently posts to the channel rather than using `thread_ts` to reply in a thread.

## Example

Send a food name in the monitored channel:

```text
Biriyani
```

The assistant should return grouped ingredients, for example:

- Main ingredients
- Spices and seasonings
- Pantry or optional items

If the text is empty or does not appear to be a food name, the prompt asks the user to enter a food item gracefully.

## Prerequisites

- An n8n instance
- A Slack workspace where you can create/configure a Slack app
- An OpenAI API account with access to `gpt-4.1-mini`
- Permission to invite the Slack app to the target channel

## Setup

### 1. Import the workflow

In n8n:

1. Select **Add workflow**.
2. Choose **Import from File**.
3. Import `Slack Automation.json`.
4. Open the imported workflow.

The JSON contains credential references and Slack/OpenAI credential IDs from the original n8n instance. These references are not portable credentials; select or create your own credentials in n8n after import.

### 2. Configure Slack

Create or configure a Slack app for the n8n instance. The app must be able to receive channel messages and send messages in the target channel. Configure its event subscriptions and OAuth scopes according to the Slack Trigger and Slack node requirements in the n8n version you are using.

Then:

1. Add the Slack app to the target channel.
2. Open **Slack Trigger** and select your Slack credential.
3. Set the trigger channel to the target channel.
4. Open **Send a message**, select your Slack credential, and set the same channel.

Keep the Slack Trigger and Send a message channel settings consistent.

### 3. Configure OpenAI

Open **OpenAI Chat Model** and select a credential containing your OpenAI API key. Confirm that `gpt-4.1-mini` is available to the credential/account. Change the model if needed.

The workflow and credentials should not be committed with real API keys or tokens.

### 4. Activate

1. Review all Slack and OpenAI credential selections.
2. Save the workflow.
3. Activate it in n8n.
4. Send a message in the configured Slack channel.

## Screenshots

![Slack automation workflow view 1](Week3-Day4-n8n_slackautomation-a.png)

![Slack automation workflow view 2](Week3-Day4-n8n_slackautomation-b.png)

![Slack automation workflow view 3](Week3-Day4-n8n_slackautomation-c.png)

## Repository files

- `Slack Automation.json` - exported n8n workflow
- `Week3-Day4-n8n_slackautomation-a.png` - workflow screenshot
- `Week3-Day4-n8n_slackautomation-b.png` - workflow screenshot
- `Week3-Day4-n8n_slackautomation-c.png` - workflow screenshot

## Notes

- The filter uses strict checks for missing `bot_id` and `subtype`, so normal Slack message payloads that are not bot/subtype events are intended to pass.
- `channel_id`, `user_id`, and `thread_ts` are prepared by the workflow but are not used by the exported Send a message configuration.
- Slack and n8n node behavior can vary by n8n version and Slack app configuration.
