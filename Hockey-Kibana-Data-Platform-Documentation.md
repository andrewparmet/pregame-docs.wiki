# Pregame Stats: Hockey

This is a quick and dirty guide to the Pregame Stats sports data platform and using Kibana to interact with the hockey data we have thrown into it.

## Wait, What Even is This?

We're building a sports data and analytics platform with the mission of removing the technical pain points of working with sports data and letting analysts get to finding useful signal as easily as possible.  For a more detailed overview of what we are and what we're making, see https://github.com/andrewparmet/pregame-docs/wiki/Pregame-Stats

## Discover the Data

We current have four kinds of data stored in the platform:

- Live Feed - All NHL game events from 2011 on, except playoffs
- Player Season Stats - Season stats for every player for their career, for every team they played on
- Team Season Stats - Every NHL team season stats
- Team Season Ranks - Every NHL team season ranks

In Kibana, the platform we're using, these data are contained in separate indexes, which you can think of as database tables. The data are accessed via index patterns; these define the data model of objects stored in one or more related indices. Currently these index patterns are:

- `test-nhl-livefeed*` - Live feed data
- `test-player-season-stats*` - Season statistics for each player
- `test-team-stats*` - Season statistics for every team
- `test-team-ranks*` - Season rankings for every team

### Kibana's Discover

Let's dive a bit more into the platform by leveraging Kibana's Discover interface. To do that, navigate to the Discover page from the side panel. Here we can view every single document in the database, ranging from individual events to team season stats. The view will look something like this:

![Overview of the Kibana Discover page](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/discover.png)

A few things to note about Kibana:

- There is a query bar (where we currently have `player.fullName.keyword : "Alex Ovechkin"`). This allows you to write any queries you like in the Kibana Query Language (KQL) syntax. An initial guide for this is provided by Elastic at https://www.elastic.co/guide/en/kibana/current/kuery-query.html, and we will be creating a simplified, sports data focused version of this over time. You can create queries and filters on any object field.
- To the right of the query bar is the time selector; all of our documents have a timestamp, you can adjust this to focus on the season(s) or even week(s) you want to focus your attention on. We currently have data up to the end of the 2020 season. If at any point you feel like there isn't the correct data (or any data) viewable, it may be that the time picker is too recent a date; push it back!
These controls on the data can be used across Kibana, so you can select what data visualizations and dashboards are leveraging, and not just the Discover dashboard.

## Visualize!

Discover is great for looking at the individual documents, but the real fun is visualization.

### Visualizations

Individual visualizations can be created under the Visualize page in the side bar. Feel free to play around and create whichever visualizations you please, but leave ones you didn't make untouched, thanks! This should hopefully be somewhat intuitive, but we have better documentation in the works. In the meantime here is a quick example where we will graph a player's goals based on whether they were even strength (EVEN), shorthanded (SHG), or scored on the powerplay (PPG).

#### Pie Graph of EV vs SH vs PP Goals

We're going to use Alex Ovechkin for this example. He scores often.

Start by going to the `Visualize` view and creating a visualization. Select `Pie Graph`:

![Creating a new pie graph](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/new_pie_graph.png)

and then select `test-nhl-livefeed*` as your data source.

This will open a basic pie graph, currently representing all events in index(s) within the current time window:

![A pie graph of all on-ice events](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/full_pie_graph.png)

This isn't very useful. Let's start by "bucketing" the data in the pie. We're going to keep the `Count` metric. Under `Buckets`, click `Add` and select `Split Slices`. In the form that appears, select `Filters` as your aggregation. We want to use this to add filters for each kind of event.

To do this we're going to write KQL expressions that match each strength code. In the "live feed" data model this is recorded at the path `result.strength.code`. We can use the `keyword` terminal operator for any path to exactly match a field. It is required for boolean queries like this one. We want to add three filters:

`result.strength.code.keyword : "EVEN"`

`result.strength.code.keyword : "PPG"`

`result.strength.code.keyword : "SHG"`

The `:` operator means "matches exactly" in KQL. If you're unsure of exactly what to match, Kibana will offer completion suggestions for you, but this takes a couple seconds to load (we aren't paying for a performant cluster at the moment). Click the `Update` button once you're done. After you do this, everything should look like this:

![Pie graph of all events broken down by strength](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/events_by_strength_pie_graph.png)

Now we see the graph broken down by events at even strength, power play, and short handed. Let's filter this view further by player (Alex Ovechkin).

Rather than filter the pie graph as we did in the `Buckets` configuration, we're going to filter the data the visualization is operating on. First let's add a filter to the data by clicked the `Add Filter` button in the top left of the screen. We want to filter that the `result.eventTypeId` field `is` `GOAL`. Notice how the value's here will auto complete for you, so you don't need to know the exact value you're looking for ahead of time. That should look like this:

![Pie graph of all goals bucketed by strength](https://raw.githubusercontent.com/andrewparmet/pregame-docs/master/hockey/general/filter_goals_pie_graph.png)

Now we're just looking at all `GOAL` events, so this is slightly more useful. But we also want to filter the data only pertaining to Alex Ovechkin. We can do this by adding another filter, but for values that may change while using the visualization (like the player we're viewing) the Kibana interface makes it easier to change queries directly in the search bar. Let's do that! Add the KQL expression `player.fullName.keyword : "Alex Ovechkin"` to search bar and press enter. That will give us this view:

![Alexander Ovechkin's goals bucketed by strength](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/ovie_goals_pie_graph.png)

Now we have only Ovechkin's goals! We can be sure it's only Ovechkin - there are no shorthanded goals (After all, who would trust him on the penalty kill?). Using KQL you can narrow the results to any player you wish, or any other filter or combination you imagine. One last thing we can modify is the time the data is pulled from; if instead of the last 15 years, we want to only view the last two, we can change that time too.

### Dashboards

Dashboards are collections of visualizations based on the same (or similar) data. This provides a shared view of the data, letting you really get your sports analysis on. If you just want to look at data and not create visualizations, you will only ever need to visit these dashboards (and ideally never need to seriously learn KQL or the rest of Kibana). We've provided a couple of Dashboards so far. Let us know what you think!

Let's quickly walk through the Player Card dashboard. This dashboard is meant to provide a quick overview of data about a specific player.

![Top of the Player Card dashboard](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/full_player_card_top.png)

![Bottom of the Player Card dashboard](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/full_player_card_bottom.png)

This Dashboard includes some documentation, some visualizations (these will populate better as we narrow down data), and some data controls, which allow dynamic queries. One visualization to note is the Half Rink Heatmap. This visualization represents event locations on a half-rink (on either side of the ice). You can probably tell where the net is based on the huge number of events in front of an area of no events. We're working to shift this over to an actual rink map, but for now this is what we got. Notice that the sum total of all hockey events looks like an eagle. We suggest that the Canadian teams work on scoring from sharp angles and the outer hash marks to form a more maple-leaf like pattern if they hope to hoist Lord Stanley's cup anywhere north of the border. This is the kind of unmatched sophisticated analysis we're bringing to the game.

We can adjust the data by using the data pickers. The top row, seen in the first screenshot, selects the player, team, and season. The bottom row, seen in the second screenshot, selects events. Let's select for our favorite goal scorer, Alex Ovechkin. Use the top picker to select Ovechkin and the Capitals. For now let's not select a season. We see the following dashboard:

![Top of Alexander Ovechkin's Player Card](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/ovie_player_card_top.png)

Now we have stuff! Notice that the data pickers added query filters on the data (seen top left); this is how we restrict the data the dashboard is using. We can see season stat summaries, goals by type by season (including a rare shorty in 2014 - let's all be proud of him!), and the terms most associated with Ovechkin against all other events (Giveaway by Alex Ovechkin, lol).

Moving on to the event based visualizations, let's select a single season. Select your favorite one now (we went with 2015). That will give us some nicer looking event visualizations:

![https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/ovie_full_player_card_bottom.png](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/ovie_full_player_card_bottom.png)

Let's use this to dive in to how Ovie puts up his goals. In the Event Type Control Form, select `GOAL`, select the `playerType` of `Scorer`, and apply the changes (We can further adjust by strength). We can now look at how his goal scoring changed over time, and where he lit the goalie up from:

![Alexander Ovechkin's 2015 goals Player Card](https://github.com/andrewparmet/pregame-docs/blob/master/hockey/general/ovie_goals_player_card_bottom.png)

As we note in the Dashboard docs, setting the event type controls breaks the above data; if you want to restore it, undo these selections.

## Canvas
Canvas is a cool thing that lets you build HTML pages that have segments auto-generated based on a data query (you can query either using KQL or SQL). We haven't done much with this yet, but we see it being pretty useful for generating game previews or postgame wraps.

# Future Work

Currently working to add the following stuff:
* More data, including per-game stats for players and teams, advanced stats, and linking coaches to stats/events
* Stats improvement, like adding relative danger and scoring situation to events.
* Bug fixes, our line data right now has issues on events that stop play and need to be corrected
* Getting Kibana's Maps view to work for hockey events, this will be superior to the heatmaps currently used
* Setting up Kibana ML to enable easy leveraging of machine learning for making ~~gambling models~~ useful analysis
