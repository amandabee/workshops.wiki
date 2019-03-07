There are a whole lot of different ways to misunderstand or be duped by data. This is my round up of good links that illustrate some of the most common problems with relying on data. Additions are welcome, but I'm looking for news stories, rather than theoretical examples.

Your job, as a reporter, is to put the data in context. Sometimes that means making an honest decision about whether or not maps are even the right way to tell the story, because [how you tell a story matters](https://archives.cjr.org/cover_story/dark_shadows.php).

# For Starters
The Quartz [guide to bad data](https://github.com/Quartz/bad-data-guide) is an excellent round up of ways data goes bad and how to work with it responsibly. Samantha Sunne's review of [challenges and possible pitfalls of data journalism](https://www.americanpressinstitute.org/publications/reports/strategy-studies/challenges-data-journalism/)  is another nice overview, as is Jacob Harris's summary of [Six Ways to Make Mistakes with Data](https://source.opennews.org/articles/distrust-your-data/).

Alberto Cairo's [round up of bad data journalism](http://www.thefunctionalart.com/2014/05/some-data-journalism-is-just-datum.html) is full of great examples of irresponsible charts, headlines the data doesn't support

## Correlation is not Causation

[![I used to think correlation was causation but then I took a statistics course.](https://imgs.xkcd.com/comics/correlation.png)](https://xkcd.com/552/)

You knew that, right? So here are some [Spurious Correlations](http://tylervigen.com/spurious-correlations) for you.

## Data is People.
Databases do not burst fully formed from the head of Zeus. The data in them is either entered by people or gathered by devices built and placed by people. That means that you can't report on data without talking to _people_.

### Incentives Corrupt
The fastest way to reduce the number of felony robberies in a single police precinct is to start classifying incidents as misdemeanors, and there’s good evidence that [New York Police Department precincts did exactly that](https://www.nytimes.com/2003/06/20/nyregion/west-side-crime-statistics-were-softened-police-say.html) when the commissioner started rewarding precincts that got their serious crime rates down.  

It isn't entirely clear why Baltimore County Police Department has more “unfounded” rape complaints than most departments nationwide, but [BuzzFeed News found](https://www.buzzfeednews.com/article/alexcampbell/unfounded) that many of those “unfounded” complaints were never really investigated. By marking them "unfounded" the department kept their "unsolved rape" statistics down. More reporting on unrecorded rapes that impact data:
+ https://www.eastbayexpress.com/oakland/too-many-rapes-dismissed/Content?oid=12633555
+ https://www.buzzfeed.com/alexcampbell/unfounded
+ http://www.pulitzer.org/winners/t-christian-miller-propublica-and-ken-armstrong-marshall-projec


VA Hospital metrics are highly gameable, often in ways that make problems worse.
+ https://www.nytimes.com/2014/05/29/us/va-report-confirms-improper-waiting-lists-at-phoenix-center.html
+ https://www.wnyc.org/story/manipulating-metrics-veterans-health-care-system
+ https://www.nytimes.com/2018/01/01/us/at-veterans-hospital-in-oregon-a-push-for-better-ratings-puts-patients-at-risk-doctors-say.html

## Inconsistent Data Entry

Sometimes there are just quirks in the way data gets recorded --  one report found that coroners don’t have solid standards about how to decide whether to record a gun death as accident or homicide and as a result, accidental homicides are split between the two categories, making it hard to track down reliable data.

## Cherry Picking Corrupts Your Results

[The Fires](https://www.worldcat.org/title/fires-how-a-computer-formula-big-ideas-and-the-best-of-intentions-burned-down-new-york-city-and-determined-the-future-of-cities/oclc/639159649) (Joe Flood, 2011) is one of a few excellent stories about the famous burning Bronx of the 1970s. One thing he covers in detail is the direct relationship between radical cutbacks in FDNY station funding in the Bronx and the rise in serious fires. The Bronx was burning because the infrastructure to put fires out had been decimated. Those closures were the outcome of a data driven process that had it's own holes: RAND's statistical team analyzed citywide response times and determined that the city could safely close a lot of Bronx firehouses -- without acknowledging that those firehouses were some of the busiest in the city and often weren't responding to fires in their immediate vicinity because they were already out fighting fires. So a very "pure" data-driven approach conveniently rationalized shuttering a lot of stations in poor areas. See also:  [Why The Bronx Burned](https://nypost.com/2010/05/16/why-the-bronx-burned/) (NY Post, May 2010) | [Goodreads on The Flood](https://www.goodreads.com/book/show/7906964-the-fires) | [Reviews: A City on Fire](https://citylimits.org/2010/06/04/reviews-a-city-on-fire/) (City Limits, June 2010)

Newsrooms cherry pick data, too. After the Wall Street Journal published a story arguing that [Cellphones Are Eating The Family Budget](https://www.wsj.com/articles/SB10000872396390444083304578018731890309450), the Atlantic took a closer look at the data and begged to differ: [What's Really Eating the Family Budget? It Ain't Smartphones](https://www.theatlantic.com/business/archive/2012/09/whats-really-eating-the-family-budget-it-aint-smartphones/262918/) (The Atlantic, 2012)

## Test Data Only Captures Test Takers

+ A widely cited (but rarely sourced) statistic says that in the UK [90% of fetuses diagnosed with Down Syndrome are aborted](https://slate.com/human-interest/2018/05/how-down-syndrome-is-redefining-the-abortion-debate.html). Worldwide, rates are [lower but comparable](https://obgyn.onlinelibrary.wiley.com/doi/full/10.1002/pd.2910_). That sounds dramatic until you consider the fact the the only way to test for trisomy 21, amniocentesis, is relatively invasive. There's no reason to test a growing fetus for Down Syndrome if you don't plan to act on the test results.

+ Any time you see a hospital that advertises high surgical success rates, ask whether that means they have the best surgeons or that they only take easy cases.

+ Crime Statistics always reflect enforcement priorities. Chicago Sun Times ran a story about exceptionally high crime rates at CTA stations, but the "crime spike" turned out to be turnstile jumping.
  + https://web.archive.org/web/20130303021058/http://www.suntimes.com/opinions/letters/18515250-474/story-misses-the-mark-on-cta-crime.html
  + http://wbezdata.tumblr.com/post/44257873024/cta-sun-times-get-in-data-fight

+ 311 calls are not a random sample of lived experiences https://nextcity.org/daily/entry/who-is-most-likely-dial-311

+ In the 70s, researchers looked at admissions rates at UC Berkeley and found that women were far, far more likely to be rejected. A closer examination revealed that women were more likely to apply to more competitive programs, so department by department, there wasn’t evidence of discrimination. This is a classic in statistics texts. http://vudlab.com/simpsons/

## Groups Are Not People
I tell you that states with more foreign born residents have more wealthy households, what’s your next question? (Are foreign born people more likely to be wealthy? No.) One study found a positive state-by-state correlation between literacy and foreign born populations: areas with high immigrant populations were likely to be more literate. That does not mean that immigrants are more likely to be literate.

Statwing's blog has a nice overview of [the ecological fallacy](http://blog.statwing.com/the-ecological-fallacy/) and Statistics Professor Andrew Gelman [added some thoughs](http://andrewgelman.com/2013/02/03/heuristics-for-identifying-ecological-fallacies/)

There are a few studies that indicate that the best way to reduce urban bicycle injuries is to increase the number of riders (citation needed -- if you have one I'm all ears) and some [contested](https://injuryprevention.bmj.com/content/9/4/380) research that indicates that helmet laws discourage cycling. One logical conclusion is that, while individual adults should be encouraged to wear helmets, mandatory helmet laws actually make cycling less safe in the big picture. I need to distill the citations on that but I have, in the past, seen data on both (and this is just an anecdote anyhow). But more than one person has come to [some funny conclusions](http://www.howiechong.com/journal/2014/2/bike-helmets) from that research. Also keep in mind that readers are bad at nuance, so when Vox published a story on [helmet laws](https://www.vox.com/2014/5/16/5720762/stop-forcing-people-to-wear-bike-helmets) a lot of people started hollering that Vox was saying cyclists shouldn't wear helmets. 

## N/A is Data Too

Look up 850 Bryant Street in San Francisco and see if you can guess why an exceptional number of [crimes in San Francisco](https://data.sfgov.org/Public-Safety/Police-Department-Incident-Reports-2018-to-Present/wg3w-h783) are mapped to that address.

Maps, IP addresses, and generalizations -- there are a few interesting ways to get data organized geographically by IP address, but you need to know how your data source handles unknown locations or you'll end up attributing a lot of things to the middle of Kansas:
+ https://splinternews.com/how-an-internet-mapping-glitch-turned-a-random-kansas-f-1793856052
+ https://splinternews.com/this-is-the-new-digital-center-of-the-united-states-1793856143
+ https://source.opennews.org/articles/distrust-your-data
+ https://www.buzzfeed.com/ryanhatesthis/who-watches-more-porn-republicans-or-democrats
+ https://www.vox.com/2014/4/21/5636040/whats-the-matter-with-kansas-and-porn

## Understand Your Data
+ 538 had to [retract a story on broadband reach](https://fivethirtyeight.com/features/we-used-broadband-data-we-shouldnt-have-heres-what-went-wrong/) because they didn't understand the data they were working from. Asking good questions helps you avoid drawing conclusions that the data can't actually support.

# Be Skeptical of Surveys

## What did you ask first?
Pew has a lot of great research about survey design. One thing they've established is that question order changes how people respond to questions. In 2003, Americans were more likely to say they support civil unions if they had already been asked whether they support gay marriage. Read their full report on [questionnaire design](http://www.pewresearch.org/methodology/u-s-survey-research/questionnaire-design/#question-order) for more findings.

## What was the question again?

Before you report on a survey, especially one with dramatic findings, make sure the actual questions line up with your reporting. 

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Keeping my powder dry on this one. I&#39;d like to see how the question was worded. Did it use the word &quot;source,&quot; without defining it? It&#39;s a term of art with a specific meaning that may have been misunderstood by some respondents. <a href="https://t.co/X6qzf3TA6x">https://t.co/X6qzf3TA6x</a></p>&mdash; Scott Klein (@kleinmatic) <a href="https://twitter.com/kleinmatic/status/1100495475688521728?ref_src=twsrc%5Etfw">February 26, 2019</a></blockquote>


# Charts, tho!

We haven't even begun to dig into all the ways that we can use bad visualization to misrepresent perfectly good data, but [I'd love to add your examples](https://github.com/amandabee/workshops/issues)!

For now, here's [QZ on a very disingenous Apple chart](https://qz.com/122921/the-chart-tim-cook-doesnt-want-you-to-see/).

# Deciding what to publish

[How you tell a story](https://archives.cjr.org/cover_story/dark_shadows.php) makes a big difference in what your readers take from your reporting.

And not everything should be published, even if you have the data. A few examples, but there are more:

+ Gun Ownership: https://www.karmapeiro.com/2013/01/04/hasta-donde-llega-la-etica-en-el-periodismodedatos/
+ Public employee salaries: https://www.americanpressinstitute.org/publications/reports/strategy-studies/challenges-data-journalism/

# There are also books
+ [How To Lie With Statistics](https://www.worldcat.org/title/how-to-lie-with-statistics/oclc/1014298802/editions?editionsView=true&referer=br), Darrell Huff  
+ [Bad Pharma](http://www.worldcat.org/oclc/958145662), Ben Goldacre (2014)
+ [Numbers Rule Your World](http://www.worldcat.org/oclc/426811960), Kaiser Fung (2011)
+ [The Tiger That Isn't](https://www.worldcat.org/title/tiger-that-isnt-seeing-through-a-world-of-numbers/oclc/650852967/editions?referer=di&editionsView=true), Blastland and Dilnot (2009)
+ [The Victory Lab](http://www.thevictorylab.com/), Sasha Issenberg  
+ [The numbers game : why everything you know about football is wrong](http://www.amazon.com/The-Numbers-Game-Everything-Soccer/dp/0143124560), Chris Anderson and David Sally (2014)
+ [The Signal and The Noise: why so many predictions fail-- but some don't](http://www.worldcat.org/oclc/957075673), Nate Silver (2015)

-----------------------------------------------------------------
# Not Yet Organized Notes

+ I haven't culled the good stuff from my older classes but I will. https://github.com/amandabee/CUNY-data-storytelling/blob/master/lecture%20notes/skepticism.md

## Unsorted / To Review

Copy pasta'd a bunch of notes when this came up on NICAR-L recently.

+ [Distrust Your Data: Jacob Harris on Six Ways to Make Mistakes with Data](http://envnewsbits.info/2014/05/29/distrust-your-data-jacob-harris-on-six-ways-to-make-mistakes-with-data/)
+ [Bad Science](http://www.badscience.net/), Ben Goldacre  
+ The [Data Journalism](https://ethics.journalists.org/topics/data-journalism/) module at [ONA ethics](https://ethics.journalists.org/)



There's a chapter in Ethics for Digital Journalists
<https://www.palgrave.com/br/book/9783319972824> on ethics in data
journalism - See also: https://onlinejournalismblog.com/2013/09/13/ethics-in-data-journalism-accuracy

 paper from a Nordic data journalism conference:
https://jyx.jyu.fi/bitstream/handle/123456789/58616/ETHICS%20OF%20DATA%20JOURNALISMI.pdf

Paul Bradshaw's list of resources and examples related to ethics in data journalism here - including some related to big data: https://pinboard.in/u:paulbradshaw/t:ethics+dj

reflection about the gun map scenario and the role of forums like NICAR in discussing ethics: http://datadrivenjournalism.net/news_and_analysis/ethical_questions_in_data_journalism_and_the_power_of_online_discussion

Markkula Center event:
+ https://www.scu.edu/ethics/focus-areas/journalism-ethics/resources/data-journalism-ethics/

Ethics of scraping:
+ https://gijn.org/2015/08/12/on-the-ethics-of-web-scraping-and-data-journalism/
