---
layout: default-full
title: "👁️ Who Gets Seen on Social Media?"
subtitle: "Exploring recommendation algorithms and visibility inequalities with YSocial"
header_title: "👁️ Who Gets Seen on Social Media?"
date: 2026-12-01 10:00:00
description: "How recommendation algorithms and network structure shape the visibility of content and creators: new YSocial research accepted at ICWSM 2027."
tags: [research]
categories: [news]
header_type: hero
header_img: assets/images/og/blog-who-gets-seen.png
published: true
---

<div class="container py-3">
<div class="row">
<div class="col-md-8" markdown="1">

<div class="alert-info-custom" style="margin-bottom: 2rem;">
<strong>New research accepted at ICWSM 2027</strong>
</div>

The recommendation system adopted by a social media platform determines which content is shown to users and how exposure is distributed among those who produce it. However, recommendation systems operate on social networks in which users already differ in the number and structure of their connections.

On real platforms, these two factors act *simultaneously*, making it difficult to attribute differences in visibility to either of them separately.

How do different recommendation strategies distribute visibility across content and creators? To what extent does the underlying social network contribute to the resulting inequalities?

We address these questions in our recent work, **"Joint Effects of Recommender Systems and Network Structure on the Visibility of Content and Creators"**, which has been accepted at the International AAAI Conference on Web and Social Media (ICWSM 2027).

<div style="text-align: center; margin: 2rem 0;">

  <img src="{{ site.baseurl }}/assets/images/who-gets-seen/graphical_abstract.png" alt="Two simulated social networks side by side. Under global popularity ranking, many creators, including several hubs, receive no recommendations. Under follower-based popularity ranking, every creator is recommended, and the largest hubs are the most visible." style="width: 100%; max-width: 700px; border-radius: 1rem; box-shadow: 0 4px 12px rgba(0,0,0,0.1);">

</div>

---

### 🔬 An Experiment with YSocial

In this study, we use YSocial to conduct controlled simulations in which we vary the recommendation strategy and the structure of the social network. 

Our objective is to understand the joint effect of **recommendation algorithms** and **network structure** on visibility allocation, independently of content semantics and individual preferences.

To this end, we adopt a traditional agent-based modeling approach. Agents publish, comment, and react to content according to fixed probabilities. Their daily activity follows a temporal distribution derived from Bluesky data. 

We compare six recommendation strategies that differ in how they select and rank content:

<div class="ys-grid three">
<div class="ys-card"><p><strong>Reverse chronological</strong>: the most recent content comes first.</p></div>
<div class="ys-card"><p><strong>Popularity</strong>: content that has accumulated more interactions is ranked higher.</p></div>
<div class="ys-card"><p><strong>Collaborative filtering</strong>: recommendations are based on the interactions of users with similar liking histories.</p></div>
<div class="ys-card"><p><strong>Follower reverse chronological</strong>: priority is given to recent content from followed accounts.</p></div>
<div class="ys-card"><p><strong>Follower popularity</strong>: priority is given to content from followed accounts, ranked by popularity.</p></div>
<div class="ys-card"><p><strong>Linear ranker</strong>: several signals, including recency, social connections, and past interactions, are combined to rank content.</p></div>
</div>

---

### 📊 Content and Creator Visibility

We distinguish between two levels of analysis: content and creators.

At the level of **content**, we measure the proportion of posts that receive at least one recommendation and how recommendations are distributed across them.

At the level of the **users producing that content**, we consider the exposure received by all their posts and the number of distinct users they reach.

The distinction is particularly relevant when assessing the effects of recommendation systems on visibility inequalities.

In our simulations, global popularity ranking concentrates visibility on a small fraction of content and creators, largely independently of the creators’ positions in the social network.

When popularity ranking is combined with follower-based candidate selection, a larger fraction of content receives at least one recommendation. At the creator level, however, visibility becomes strongly associated with network degree: highly connected creators receive a disproportionate share of recommendations.

Thus, the structural advantage of highly connected creators emerges from the combination of popularity ranking and follower-based candidate selection, rather than from popularity ranking alone.

<div style="text-align: center; margin: 2rem 0;">

  <img src="{{ site.baseurl }}/assets/images/who-gets-seen/visibility_P_vs_FP.gif" alt="Animation over 30 simulated days. On the left, global popularity ranking colors a scattered subset of creators, while many hubs stay white. On the right, follower-based popularity ranking colors every creator, with the darkest colors on the largest hubs." style="width: 100%; max-width: 700px; border-radius: 1rem; box-shadow: 0 4px 12px rgba(0,0,0,0.1);">

  <p style="font-size: 0.9rem; color: #5f6368; margin-top: 0.75rem;"><em>The evolution of creator visibility over 30 simulated days under two popularity-based recommendation strategies. Node size represents the number of social connections, while color intensity represents the accumulated number of recommendations received by each creator. White nodes have not been recommended yet.</em></p>

</div>

These results highlight the importance of evaluating visibility separately for content and creators: greater content coverage does not necessarily imply a more equal distribution of exposure among creators.

Similarly, measuring *how unequal* the distribution of visibility is does not necessarily tell us *who* benefits from a recommendation strategy.

<div style="text-align: center; margin: 2rem 0;">

  <img src="{{ site.baseurl }}/assets/images/who-gets-seen/what_vs_who_gets_seen.png" alt="Dot chart comparing the six strategies on three measures. Popularity: 2% of posts recommended, creator Gini 0.85, 11% of visibility to the 10% most-connected creators. Follower popularity: 74% of posts, Gini 0.73, 60% to the most-connected creators. Collaborative filtering: 99% of posts, Gini 0.26, 11%. Reverse chronological: 38%, 0.32, 10%. Follower reverse chronological: 93%, 0.37, 24%. Linear ranker: 98%, 0.43, 32%." style="width: 100%; max-width: 700px; border-radius: 1rem; box-shadow: 0 4px 12px rgba(0,0,0,0.1);">

  <p style="font-size: 0.9rem; color: #5f6368; margin-top: 0.75rem;"><em>Global popularity ranking recommends only 2% of posts, but its visibility is not tied to network position: the 10% most-connected creators get about their proportional share. Follower popularity ranking recommends 74% of posts, yet those same creators collect 60% of all recommendations.</em></p>

</div>

---

### ⏳ Early Popularity and Future Visibility

We also investigate the role of recommendation systems in generating **feedback loops**.

Under popularity-based ranking, recommendations provide content with opportunities to accumulate interactions, which in turn increase its chances of being recommended again.

We quantify this process by measuring the correlation between the popularity accumulated by a post at a given age and the recommendation exposure it receives during the remainder of its lifetime.

Under global popularity ranking, this association becomes almost perfect within the first hours of a post's lifetime.

Since agents select content uniformly at random from their feeds, this association emerges without differences in content relevance or user preferences. **Popularity ranking alone can generate cumulative advantage in this setting.**

The association is weaker when popularity ranking is combined with follower-based candidate selection, and is close to zero under collaborative filtering in our experimental setting.

<div style="text-align: center; margin: 2rem 0;">

  <img src="{{ site.baseurl }}/assets/images/who-gets-seen/popularity_reinforcement.png" alt="Line chart of the rank correlation between a post's popularity so far and its later exposure, by hours since publication. Popularity stays at about 1 from the second hour. Follower popularity rises from 0.2 to about 0.75 at 28 hours. Linear ranker and follower reverse chronological stay below 0.25. Collaborative filtering stays near 0." style="width: 100%; max-width: 700px; border-radius: 1rem; box-shadow: 0 4px 12px rgba(0,0,0,0.1);">

  <p style="font-size: 0.9rem; color: #5f6368; margin-top: 0.75rem;"><em>How strongly the popularity a post has gathered so far is associated with the exposure it will receive later (Spearman rank correlation), as a function of the post's age.</em></p>

</div>

---

### ⚙️ Sensitivity to Experimental Settings

We further assess the extent to which our findings depend on the experimental configuration.

<div class="ys-grid two">
<div class="ys-card"><p>How does visibility allocation change as the population increases?</p></div>
<div class="ys-card"><p>What is the effect of increasing the number of posts in a feed?</p></div>
<div class="ys-card"><p>How does a longer content lifetime affect exposure?</p></div>
<div class="ys-card"><p>How do different network topologies affect creator visibility?</p></div>
</div>

These patterns emerge under different network structures, platform sizes, content lifetimes, and feed sizes, although these factors can substantially affect the extent of visibility inequalities.

Among the network properties considered, degree heterogeneity has a stronger effect than additional clustering on the visibility advantage of highly connected creators. System scale also affects the interaction between network structure and ranking: as the simulated platform grows, follower-based popularity ranking increasingly resembles global popularity ranking in terms of content concentration and popularity reinforcement.

The full results of the sensitivity analysis are available through an interactive dashboard.

<div style="text-align: center; margin: 2rem 0;">

  <a href="https://ofat-sensitivity-dashboard.github.io/"><img src="{{ site.baseurl }}/assets/images/who-gets-seen/dashboard.png" alt="Screenshot of the interactive dashboard of the sensitivity analysis." style="width: 100%; max-width: 700px; border-radius: 1rem; box-shadow: 0 4px 12px rgba(0,0,0,0.1);"></a>

</div>

The dashboard allows users to compare visibility metrics across recommendation strategies, network topologies, and parameter configurations.

👉 **[Explore the interactive dashboard](https://ofat-sensitivity-dashboard.github.io/)**

---

### 🌐 Studying Recommendation Systems Through Simulation

On real social media platforms, visibility is the result of the joint action of recommendation algorithms, social network structure, user behavior, and content characteristics.

Assessing the contribution of each of these factors is difficult, particularly given the limited information available on feed-generation mechanisms and on content that is eligible for recommendation but never shown.

YSocial provides a controlled environment in which we can observe the (normally) invisible data, vary recommendation strategies and network properties, and repeat experiments under different conditions.

Simulation therefore provides a complementary approach to empirical research on social media, allowing us to isolate mechanisms that are difficult to study separately through observational data.

An extension of this work would be to investigate how these mechanisms interact with heterogeneous user preferences, content semantics, and the evolution of social networks.

These are directions for future work that we plan to explore using YSocial.

---

### 📚 Paper, Code, and Data

**Joint Effects of Recommender Systems and Network Structure on the Visibility of Content and Creators**<br>

Virginia Morini, Valentina Pansanella, Luca Pappalardo, Dino Pedreschi, and Giulio Rossetti.<br>

*Accepted at ICWSM 2027.*

- 📄 [Read the paper](https://arxiv.org/pdf/2607.00258) (preprint; the camera-ready version will be available soon)

- 💻 [Code](https://anonymous.4open.science/r/icwsm-recsys-visibility-7864/)

- 📦 [Simulation data](https://tinyurl.com/YSocialRecsysSimulationData)

- 📊 [Explore the interactive results](https://ofat-sensitivity-dashboard.github.io/)

We look forward to presenting this work at ICWSM 2027.

---

<div style="text-align: center; margin: 2rem 0;">
<a href="{{ site.baseurl }}/download" class="cta-primary" style="margin-right: 1rem;">🚀 Download YSocial</a>
<a href="{{ site.baseurl }}/first_simulation" class="cta-secondary">▶️ Run your first simulation</a>
</div>

</div>



<div class="col-md-4">
<div class="blog-sidebar" style="position: sticky; top: 20px;">

<h4 style="font-weight: 700; margin-bottom: 1rem;">Recent Posts</h4>

<div style="margin-bottom: 2rem;">
{% for post in site.posts limit:5 %}
<div class="sidebar-post" style="padding: 1rem; margin-bottom: 1rem; background: var(--card); border-radius: 0.5rem; border-left: 3px solid {% if post.url == page.url %}var(--accent){% else %}var(--line){% endif %};">
  <a href="{{ post.url | relative_url }}" style="text-decoration: none; font-weight: {% if post.url == page.url %}700{% else %}500{% endif %}; display: block; margin-bottom: 0.25rem;">
    {{ post.title }}
  </a>
  <small style="color: var(--muted);">{{ post.date | date: "%b %d, %Y" }}</small>
</div>
{% endfor %}
</div>

<h4 style="font-weight: 700; margin-bottom: 1rem;">Navigation</h4>
<div style="display: flex; flex-direction: column; gap: 0.5rem;">
  {% if page.previous.url %}
    <a href="{{ page.previous.url | relative_url }}" class="nav-button" style="display: block; padding: 0.75rem 1rem; background: var(--card); border: 1px solid var(--line); border-radius: 0.5rem; text-decoration: none; font-weight: 600; transition: all 0.3s;">
      ← {{ page.previous.title }}
    </a>
  {% endif %}
  {% if page.next.url %}
    <a href="{{ page.next.url | relative_url }}" class="nav-button" style="display: block; padding: 0.75rem 1rem; background: var(--card); border: 1px solid var(--line); border-radius: 0.5rem; text-decoration: none; font-weight: 600; transition: all 0.3s;">
      {{ page.next.title }} →
    </a>
  {% endif %}
</div>

</div></div>
</div>
