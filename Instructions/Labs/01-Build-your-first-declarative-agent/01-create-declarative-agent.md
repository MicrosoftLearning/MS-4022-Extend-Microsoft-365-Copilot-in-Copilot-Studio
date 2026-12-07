---
lab:
  title: '1.1: Create a declarative agent'
  description: In this exercise you will create a declarative agent using generative AI, refine the instructions, publish the agent to Microsoft 365, and test the agent in Microsoft Copilot.
  duration: 20 minutes
  level: 200
  islab: true
  primarytopics:
    - Microsoft 365
    - Microsoft 365 Copilot
---

# Create a declarative agent

In this exercise you will create a declarative agent using generative AI, refine the instructions, publish the agent to Microsoft 365 and Microsoft Teams, and test the agent in Microsoft Copilot.

This exercise should take approximately **20** minutes to complete.

## Create a declarative agent using generative AI

Start by creating a new declarative agent in Copilot Studio. Use generative AI to draft the instructions and properties for the agent.

1. In a web browser, navigate to [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) at `https://copilotstudio.microsoft.com`.

1. If not already signed in, sign in using a work or school account where you have permission to create in Copilot Studio.

1. If prompted to stay signed in, select **Yes**.

1. Make sure you are in the Copilot Studio classic experience. If you are using the new Copilot Studio experience, select the ellipsis **(…)** next to your account in the lower-left corner, and then select **Open classic experience** before proceeding. On the **Share feedback before opening the previous experience?** dialog, select **Skip feedback** to close it.

1. If prompted, on the **Welcome to Microsoft Copilot Studio** page, select your country/region and then select **Get Started**.

1. Skip any welcome messages if they appear.

1. When you reach Copilot Studio, you'll likely start on the Home page for creating a new agent.

    ![Screenshot of the conversational interface for creating a custom agent.](../Media/copilot-start-screen.png)

1. In the upper-right corner of the page, verify that the Environment Selector shows the environment you created for this lab. If it shows the default environment, select the Environment Selector, then select the environment you created.

1. Select **Agents** in the left side navigation panel.

1. Select **Microsoft 365 Copilot** from the agents page.

1. On the **Microsoft 365 Copilot** agent page, select **+ Add** within the **Agents** section.

    ![Screenshot of the Microsoft 365 Copilot agent page in Copilot Studio.](../Media/add-copilot-agent.png)

    You're sent to the agent creation page, where you can define the details of the agent you want to build.


## Configure the agent and define instructions

Next, configure the agent's properties and metadata manually to ensure consistent results for this exercise.

1. In the **Name** field, enter `Product support`.

1. In the **Description** field, enter `A product support agent that can answer queries about Contoso Electronics products`.

1. In the **Instructions** text box, enter the following:
  
    ```text
        - You are an agent tasked with answering questions about Contoso Electronics products.
        - Start every response to the user with "Thanks for using a Copilot agent!" and then answer the questions and help the user.
        - Do not answer questions unrelated to Contoso Electronics products.
        - Maintain a helpful and approachable tone throughout interactions.
    ```

1. Note that suggested prompts are generated using generative AI. Leave the **Suggested prompts** section empty for now. You will update these prompts in an upcoming exercise.

1. Select **Create** at the top of the page to create the agent.  After a few moments, you are taken to the agent's overview page.

## Test the agent in Copilot Studio

Next, test the behavior of your agent in the test pane within Copilot Studio before publishing to Microsoft Copilot.

1. From the **Product Support** agent overview page, note in the **Publish details** section that the agent is not yet published.

    ![Screenshot of the Product Support agent page before publishing.](../Media/product-support-publish-details.png)

1. If the **Test your agent** pane is not displayed to the right of the agent overview information, select the **Test** button next to the **Publish** button to open the test pane.

1. In the prompt box within the test pane, enter `What can you do?` and submit your message.

1. Wait for the response. Notice how the response starts with the text "Thanks for using a Copilot agent!" as instructed in the instructions you defined for the agent earlier.

    ![Screenshot of the test pane conversation with the product support agent.](../Media/product-support-test-pane.png)

    Also notice that the agent currently has instructions but does not yet have any custom knowledge sources or actions. You haven't configured the agent to be able to accurately answer questions about Contoso products yet. You'll do this in the next exercise.

> [!NOTE]
> If you need to edit your agent, select **edit** in the **Details** section of the agent overview page. Save your changes. Before testing again, select the **New Chat** button inside of the test pane.

## Publish the agent to Microsoft Copilot and Microsoft Teams

Next, publish your agent to Microsoft Copilot and Microsoft Teams. From the **Product Support** agent overview page:

1. Select the **Publish** button. You're prompted to enter information about your agent that will be displayed to users in Microsoft Copilot and Microsoft Teams.

   > [!NOTE]
   > The information on this form is used to populate the catalog entry in your organization's Office and Teams Catalogs and the Microsoft Admin Center Integrated Apps list. It isn't used by the Microsoft Copilot language model to invoke your agent.

1. In the **Short description** text box enter `Answers questions about Contoso Electronics products`, replacing the automatically generated content.

1. Accept the default suggestions for the remaining fields.

1. Select **Publish**.
    
    ![Screenshot of the Publish agent window before selecting the Publish button.](../Media/publish-window.png)

1. Wait for the agent to be published.  Do not close the modal window during publishing. This may take a few minutes.

   > [!NOTE]
   > When you select **Publish**, a bot resource corresponding to your agent is provisioned in your tenant's Microsoft Entra ID environment. The resource allows users to interact with the agent in Microsoft Teams.

1. Once the agent is published, the **Availability options** window appears.

1. Under **Share link**, select **Copy** to copy the share link for your agent, then select **Done**.

    ![Screenshot of the Availability options window highlighting the Copy button.](../Media/share-link-copy.png)

1. Notice that the **Publish details** section of your agent's overview page reflects that the agent has been published.

    ![Screenshot of the publish details section of the Product Support agent in Copilot Studio.](../Media/publish-details.png)

    If you need to copy the Share Link again, select **Availability options** from the **Publish details** section.

1. Open a new tab in your web browser, paste the share link into the URL bar, then select **Enter**. If prompted to open Microsoft Teams, select **Cancel**, and then select **Use the web app instead**. A modal window appears with an overview of your agent. This displays the user-facing information you provided about your agent during publishing, as well as the permissions required by your agent.

    ![Screenshot of the modal window providing overview info for the Product Support agent before it's added to Microsoft Copilot.](../Media/product-support-add-agent.png)

1. Select **Add** to add your agent to **Microsoft Teams**.

1. Wait for your agent to be added. Your agent is launched first in Microsoft Teams.

## Test the agent in Microsoft Copilot

Next, let's test the agent in Microsoft Copilot and validate its functionality in both the **immersive** and **in-context** experiences.

Following the previous steps, you are currently in the **immersive** agent experience. Notice in the **Agents** section of the pane to the side of the chat interface that **Product Support** is selected as the agent you are currently chatting directly with.

1. Navigate to **Microsoft Copilot** by selecting the **App launcher** (grid icon) in Microsoft Teams, or by opening [Microsoft Copilot](https://copilot.cloud.microsoft.com) at `https://copilot.cloud.microsoft.com`.

1. Select the **Product Support** agent from the **Agents** section of the left navigation pane.

   ![Screenshot of the immersive experience with the Product Support agent in Microsoft Copilot.](../Media/product-support-immersive.png)

   > [!NOTE]
   > If the **Product Support** agent is not displayed in the **Agents** section of the left navigation pane, select **More agents & plugins**. Then under **Your agents**, pin the **Product Support** agent and select it from the list.

1. In the prompt box, enter `What can you do?` and submit your message.

1. Send the message and wait for the response. Notice how the response starts with the text "Thanks for using a Copilot agent!" following the guidance you provided in the agent's instructions.

   Continuing in the browser, let's test the **in-context** experience.

1. Above the **Agents** section in the sidebar, select **New** to start a new conversation with Microsoft Copilot, exiting your immersive chat with the **Product Support** agent.

    ![Screenshot of the Copilot button in the sidebar of Microsoft Copilot.](../Media/select-copilot.png)

1. In the prompt box, enter the `@` symbol. A flyout appears with a list of available agents.

    ![Screenshot of Microsoft Edge showing the agents flyout in Microsoft Copilot.](../Media/copilot-agents-flyout.png)

1. In the flyout, select **Product Support**. You're now chatting with your Product Support agent **in-context** within a conversation with Copilot, meaning your agent can consider context from your conversation with Copilot.

    ![Screenshot of Microsoft Edge showing Microsoft Copilot. The status message 'Chatting with Product support' is highlighted.](../Media/product-support-in-context.png)

1. In the prompt box, enter `What can you do?` and submit your message.

1. Wait for the response. Notice how the response starts with the text "Thanks for using a Copilot agent!" following the guidance you provided in the agent's instructions.

1. To exit the in-context experience, select the (X) in the status message. Notice the status message is removed and a message is displayed in the chat window that indicates that you're no longer chatting with the Product Support agent. You are able to continue the conversation directly with Copilot.

    ![Screenshot of Microsoft Edge showing Microsoft Copilot. The cross icon in the agent status message is highlighted.](../Media/exit-in-context-experience.png)

You've now tested your agent in both the immersive and in-context experiences in Microsoft 365 Copilot.
