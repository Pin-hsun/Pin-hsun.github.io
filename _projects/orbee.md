---
layout: page
title: Orbee
description: AI-powered strengths-based journaling with gamified peer support
img: assets/img/projects/orbee.png
importance: 1
category: Digital Mental Health
github: https://github.com/Pin-hsun/Orbee
related_publications: false
---

I designed and built the app, including its AI-guided strengths-based journaling module and gamified peer-feedback module, and ran participatory design through surveys, interviews, and co-design workshops.

Orbee is an app that enhances self-esteem through strengths-based journaling. It pairs an AI-powered journaling chatbot with a gamified social space where peers recognize each other's strengths.

website: [app.orbee.space](https://app.orbee.space/)

## System Overview

Our application includes two modules: AI-powered strengths-based journaling and gamified social interaction. In the journaling module, a chatbot guides users to reflect on a difficult experience and recognize the strengths they showed in handling it. In the social interaction module, users can share these reflections with peers, who respond with short, strength-focused feedback. Each response becomes a reward in the form of a universe creature, Orbee, that users can collect and display, which encourages continued use.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/orbee.png" alt="The four Orbee screens, A to D" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

**Figure 1.** The Orbee app. (A) The chat screen, where a user writes a journal entry through conversation with the chatbot. (B) An Orbee carrying the diary entry and the strength identified by a peer. (C) The reply screen, where a reader chooses a Witness or Blessing gem, a category and a trait, and writes a short message to the writer. (D) A user's personal planet, where Orbees are collected and displayed.

### 1. AI-powered strengths-based journaling

Many AI chatbots for digital mental health are designed around short exchanges, because it is hard to guide a long dialogue toward a goal and keep it coherent as it grows. However, meaningful psychological change, such as a more positive view of oneself, is unlikely to occur within a single conversation. It typically develops through repeated practice over time. To balance these two constraints, we embedded the chatbot in a journaling module. Each entry involves only a short, structured conversation, while repeated entries over time provide the sustained practice needed for lasting change.

Our AI-powered, strengths-based journaling module helps users shift from dwelling on what went wrong to recognizing the strengths they already used. The conversation has two stages with different goals: clarifying the event and building a strengths-based narrative. Each stage ends with a wrap-up, in which the chatbot helps the user summarize the conversation into a journal entry.

In the first stage, a user begins by rating their mood and writing about a difficult situation (Figure 1A). The chatbot then guides them to reflect on their emotions, thoughts, and behaviors during the event. This step is adapted from the cognitive triangle in cognitive behavioral therapy (CBT), and it helps users clarify what happened and examine both their inner process and their outward reaction.

Once the event is clarified, the chatbot moves to the second stage and invites users to explore the experience more deeply using techniques from narrative therapy. These include externalization (separating the person from the problem), unique outcomes (moments when the person handled the problem), and re-authoring (building a more empowering account of oneself from those moments). This stage helps users build an alternative narrative, one in which they are stronger than their original problem-focused story suggests, and re-examine the resources they can draw on to face difficulties in their lives.

Finally, the chatbot gives users the two wrap-ups, one from each stage, and asks them to rate their mood again. Placing the original story beside the strengths-based one lets users see how their view of the event and their mood have changed (Figure 1B). Repeated over time, these entries build a record of strengths-based stories, which users can then share with peers in the social interaction module.

### 2. Social support and interaction

The social interaction module is guided by three design goals. First, it should help users build a journaling habit and a sense of community (G1). Second, users should receive specific, strengths-focused affirmation from others that strengthens the self-reflection they begin in the journaling module (G2). Third, it should help users construct a positive self-image by displaying meaningful moments from their lives (G3). The sections below explain how each design decision serves these goals.

Many AI chatbots for digital mental health are limited to one-to-one interaction between the user and the agent, with little interaction among users. This design makes it hard to keep users engaged. Stand-alone chatbots without human support tend to have higher attrition, while social influence and peer support are linked to better adoption and retention in digital mental health tools. The perceived presence of a real person can also increase the effort people invest in a task. We therefore bring peers into the journaling process to help users build a journaling habit and a sense of community (G1).

Our social features have two main parts. First, we adopt an exchange diary, in which users share journal entries with peers and receive replies in return. Second, each reply hatches an Orbee that the user collects and displays on a personal planet, which other users can visit to read the diary entries on display. To provide specific, strengths-focused affirmation from others (G2), we combine the common exchange diary format with a gem-gifting mechanic. Because untrained peers often find it hard to write supportive responses in free text, our readers respond by gifting a gem of one of two types. A Witness gem names a strength the reader saw in the story, and a Blessing gem offers what the reader thinks the writer might need in that situation. To reply to a diary, the reader selects a gem that represents the strength that best fits the writer and adds a short message explaining why they see this strength or why they are offering this blessing (Figure 1C). This strengths-focused feedback gives writers a second chance to reflect on their experience: after reflecting with the chatbot from their own perspective, they see it again through the eyes of a peer.

When a diary receives a gem, it hatches an Orbee that matches the type of the gem. Each Orbee represents a unique moment in the user's life and carries a strength that others have noticed. Users display the Orbees they choose on their personal planet (Figure 1D), and together these Orbees form a collection of meaningful moments that builds a positive self-image (G3). Users can also visit other users' planets and read the diary entries on display, which turns the platform into a shared space where users see peers' experiences. Because users choose which Orbees and entries to display, and entries are anonymous, they remain in control of what they share.

In summary, our social interaction module turns the private act of journaling into a shared exchange: peers recognize the strengths within the reframed narratives that users co-write with the chatbot, and users keep these affirmations as a lasting record by placing the resulting Orbees on their planet. We expect this combination to strengthen users' self-esteem, because strengths grounded in a user's own experience are confirmed by real peers, and consolidated over time as a collection users can return to.
