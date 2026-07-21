
# 2026-07-21
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance | 

## Agreed Actions
**Priority**

- [ ] [JL] Get Bibtext box working
- [ ] [KH] Investigate and fix missing rubin data

**Else**

- [ ] [JL] GH Actions
- [ ] [KH] Get Dev env in Saclay
- [ ]  [JL] Add comments
- [ ] [JL + HS] Improve UI + Search
   - tags top of object page
   - tags and search page to be combined
   - search through multiple tags at once. Should be able to order by them 
(HS to write better specs by end of week) 

## Minutes
### Kyle Reporting
* New data sources - Now pulling ATLAS forced photometry 
* Schema change complete. This includes parallel tables for the staging alerts that come from alert cross matching are there. The front end doesn’t exist for that yet 
* Alerts are now returning quicker thanks to better indexing 


### Jack 
* schema change from kyle implemented in UI and Tarxiv front page updated with better lay out (see agreed actions from last time)


### Issues
- Missing Rubin Data including for some new objects e.g. 2024lwa
- Missing citation box on some objects

### Next:
- Open access: search page and lightcurve page should be accessible to all
- back end stuff: Make GH actions, make a dev env (need julien to give kyle access to hardware)
- Adding comments: requested by Kyle and Heloise. Comments should be like tags (visible to teams or users, Not global)

Global comments don't make sense because a comment important enough to be global should be an astronote. 


# 2026-06-05
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance | 

## Agreed Actions
- [x] [KH] Push the new TarXiv schema and API mods to main 
- [x] [JL] ensure all works with new schema
- [x] [KH/JL] Disconnect ATLAS data from TarXiv front page and API 
- [ ] [JL] TarXiv back up regularly (once a week). 
- [ ] [JL] Make team admins able to remove people from Teams
- [x] [JL] to make small tweaks to front end:
    * move the cards for the Aladin widget next to the table of metadata
    * move the tags card next to citation card
    * add RA DEC (HH:MM:SS,xx degree:seconds:arcsec,xx) to top of the page
    * Make cone search bar a space separated bar  (same format)

## Minutes
* Kyle: 
   - Created a new schema system for the meta data. **Lightcurves remain the same**
   - Added new TarXiv IDs, which are used as index instead of the 20XXabcde. This is based on a similar system as ASASSN. This is important if  we end up having, as we hope, pre-TNS candidates. 
   - Added field for what source prompted us to ingest this object into TarXiv
   - If  a field doesn’t exist E.g. redshift it doesn’t say Nill , the field just isn’t there. 
   - need to alter the API so it is compatible with it.
   - [JL] has linked up the new schema to his dev env.
   - Summary of Changes from kyle (done and to-do):
      1. Data sources module (already changed). How stuff is pull from telescopes and put in schema
      2. Pipeline: packaging the data from the different sources into lightcruev and meta json data. Meta is what changes. Mostly done. 
      3. API that retrieves data from couchbase needs to be tweaked: he has to change something on his end so if user searches for TNS name it will still work but the search is for tarxiv internal names. 
 
* Jack:
   - New webpage with citations box, tags and teams, 
   - Can’t yet kick people out of team if you own it → TO DO 
   - Can search for users and add them to your team. 
   - Back ups? Data management plan from julien has not manifested. 
   - [HFS] I thought there was a back up running every week or every month? Jack will focus on that first (after doing changes to the UI like moving the aladin card to being next to the metadata) and then maybe hit back log later. 



# 2026-04-22
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance | 
**[JB]** James Briandt |

## Agreed Actions
- [x] **[JB]** and **[JL]** to merge in the last PRs
- [x] **[HS]** to talk to ATLAS leadership about the TarXiv stream and what data source they will allow us to use. 
- [x] **[HS]** Ask Ken Smith about how to best query Rubin data 
- [x] **[KH]** Look into how to query Fink for the Rubin data. (will use the easiest way to grab the data)

## Minutes

### Reporting
* Update [JB] (his last meeting with us):
  - Passed on his updates to [JL] at the end of March.
  - ORCID Auth works on tarxiv
  - Added better tabular display of the meta data
  - Started working on API changes but PR is not well tested and not mature as of yet. Passed to [JL]

* Update [JL]:
  - Jack working on other projects. Mostly focused on supporting James B

* Update [KH]:
  - EAD abstract accepted for a flash talk and e-poster
  - Helped [JB], [JL] with font-end issues 
  - Worked on deployment of the cross-matching service! There is a hopscotch stream for cross-match alerts. 
  - SCAT: wants to use our steam to trigger [SCAT](https://arxiv.org/abs/2210.09322) 
  - [HS] needs to talk to ATLAS leadership about the Tarxiv stream (Can we use the ATLAS data from prod or do they not want to in which case we would have to move to the ATLAS forced photometry)
  - Future plans  regarding ASASSN - will deploy broker for ASASSN mostly beneficial for Tarxiv - will ingest low sigma detection. Use separate host galaxy crossmatching called PROBST (like sherlock or mangrove)
  - Other data sources:  GOTO stuff doesn’t work right now - getting the lightcurve returns a server error. 
  - [HS] to introduce Kyle to Dan to work this out.  
  - Will be super available in May, then in Kyle with be at broker’s meeting in June and go to EAS in July 

* Update [HS]:
  - Added Issue regarding ingesting the Rubin data. The slight problem is with API rates but maybe can be circumveted using clever queries. [HS] to ask ken if can query Lasair to get lightcurve for a diaObjectId (need relation between diaObjectId and diaSourceId no? So if have tns name can find diaObejctId and then the lightcurve?)
  - [KH] says that he will use the simplest way to query the data anyway. 
  - Provided link to the [Lasair API documentation](https://github.com/LasairVRAs/lasair_user_tutorials/blob/main/API_recipes.ipynb) 



# 2026-02-17
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance | 
**[JB]** James Briandt |

## Agreed Actions
- [x] **[JL]** keep on working on the ORCID stuff
- [x] **[JB]** Merge front end dev branch to main + keep working on front end. 
- [x] **[HS]** Send kyle example of schema
- [x] **[HS+KH]** Write Abstract for EAS


## Minutes
* Update [JL]: 
  - Looking at orcid - need to register on their website. 
  - One thing needed is a secure http return URI. 
  - That needed the enginx, which he’s worked on and gotten working. 
  - Dashboard and API working well
  - In the end the enginx docker worked well
  - Will keep on working on the ORCID stuff

* Update [JB]: 
  - Website front end improved and nearly ready to be merged in!
  - Website now connected to API
  - Dark mode!
  - Aladdin added
  - Added a token to all the front end requests so the data is safe

* Update [KH]:
  - Fixed the mag rates
  - Need to run bulk request to fix the old ones but the new ones are all right
  - JP gave kyle the tools to grab ZTF stream. 
  - Needs stream from LSST - at least an example of the formatting of the data
  - KH can do giant crossmatching by use a giant server that other people aren’t currently using but eventually that server will go away.      JP can’t give him anything as big as what he has.
  - Trying to talk with JP to port that infra to CNRS. 
  - Will be in europe for all of june! Will be at EAS in early july. Could present at EAS
  - Wants to present at EAS and will put in an abstract submission. **HS to help**


- [KH]: What about the open supernova catalogue issue?
- [HS]: will want to add existing catalogues with science grade data but want to have a tool on the front page to make it very easy to get the citations for all the relevant data sources 


- [JL] if the domain is what needs to be used by users - is it fine to break or should we have a mini dev instance to test on?
- [KH] would be nice but we’re all busy and we all know it’ll break. 



# 2026-01-29
**[JL]** Jack Leland (note taker) |
**[HS]** Heloise Stevance (note editor) | 
**[JB]** James Briandt |

### Updates: 
* [Heloise] Lasair-LSST pipes are borken on rubin and Lasair side but coming together. Will be delivering the TarXiv filter through Lasair next week
* [James] Dark mode implemented 
* [James] Archive-like styling implemented. Some tinkering/polishing left to do
* [James] Progress made on api-dashboard coupling. Split across branches
* [Jack] Switched from Supabase + Auth -> Postgres + ORCID OAuth. Blocked by no redirect-URI with SSL certificate
* [Jack] Boilerplate nginx + lets encrypt implemented. Initial testing did not work


### Actions
- [x] [Jack] Finish nginx implementation
- [x] [Jack] Start testing orcid integration
- [x] [Jack] Talk to Kyle about shenanigans with Flask + WSGI
- [x] [James] Finish polishing frontend styling
- [x] [James] Merge across coupling changes
- [x] [James] Finish PRs for python versions + dark mode
- [x] [James] Have a stab at Aladin widget (if “trivial")
- [x] [Heloise] Deliver the TarXiv filter through Lasair


### Long term wants: 
* Bibtex button - generate_reference_list
* Aladin integration


# 2026-01-20
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance | 
**[JP]** Julien Peloton |
**[JB]** James Briandt |

### :notebook: Agenda
* **[JL]** Intro James + update auth
* **[KH]** Updates mag rate
* **[HS]** Update Lasair LSST
* **[JP]** Update back up strategy

### :white_check_mark: Agreed Actions Summary
- [x] **[JP]** send ORCID oauth stuff to Jack
- [ ] **[JL]** Add ORCID to our auth process
- [x] **[HS]** tell JL when tarxiv.com confirmed online
- [x] **[JL]** add engin-X to docker 
- [x] **[JB]** Fix MJDs
- [x] **[JB]** Add dark mode to website
- [ ] **[JL]|[JB]** Do another data dump



### Minutes
* [JL] basic auths stuff working
* [JP] authentication with ORCID is an option that could make our life easier because they handle the Auth + most researchers also have ORCID, that will avoid a large portion of bots and it will mean that people have their affiliations already in there correctly. It's an oauth flow so nothing new. JP to send stuff to Jack to sort this out
* [JL]  made tables to store user info and tags relationships
* [JB] has nearly moved flask API to FAST API
* [KH] no need to do that + there is a lot of his processes tangled in the API and made fast 
* [HS] Why had we considered a move to FAST API
* [JL] It's faster and for scaling up purposes
* [KH] Flask API should be fast enough
* [All] Move to FAST API no longer on

* [KH]  mag rates broken and need to be fixed
* [HS] are we stil lingesting TNS
* [KH] Yes 

* [KH] Request for Jack - can MJDs be formatted on plots to show days as integer part (not 61.0599k)
* [KH] can we put front end on a public port so can send to colleagues
* [JL] can make port 8050 public?
* [JP] move to other port please (port chosen, not written here)
* [JP] We should get a domain name
* [HS] Bought domain name [tarxiv.com](http://tarxiv.com/). Will take 48h to process
* [JP] we need to deploy engin-x through docker but no time right now
* [HS] maybe Jack can take it on
* [JL] agrees and [JP] offers to assist 
* [KH] Can we have dark mode on the website.
* [HS] What about back up strategy?
* [JP] No time to think about it
* [JL] Are the data dumps not enough for now since if fails we just need to spin up the docker images and mount the data
* [JP] yes probably actually
* [JL] Should probably try it at some point
* [JP] agrees
* [ALL] next meeting February 19th 9.30 UK time

# 2025-12-16
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance

Excuses: **[JP]**  Julien Peloton 

### :notebook: Agenda
* **[JL]** Update on TarXiv front end [[PR#49](https://github.com/tarxiv/tarxiv/issues/49)]
* **[KH]** Any updates
* **[HS]** Answer KH question about numbers 
* **[HS]** Report on Lasair stream with VRAs and implications for feeding a "staging" database

### :white_check_mark: Agreed Actions Summary
:crab: 
- [ ] [JL] **Cron job once a week on the second location. Data dump once a day in saclay.**
- [x] [JL] Get on with Auth (his favourite approach) and a relational database (e.g. postgres)
- [x] [HS] Make Tarxiv filter in Lasair with not variable stars or bright stars
- [x] [KH] scale up the cross-matching to hold 5 days of LSST not one (should already work at scale with Lasair filter)


:penguin: 
- [ ] [HS] When Lasair public send KH the snippet of code to listen to tarxiv filter in Lasair
- [ ] [KH] Help jack with the cone search optimisation

:snail: 
- [x] [JP] Back up strategy for TarXiv?


### Complete Minutes
* [JL] update on auth system + maybe need relational database
* [KH] can use OAuth and google sing up 
* [JL] what about open source
* [HS] yeah we can relax the OS requirement for this because easier and they won’t charge us for this
* [JL] we still need relations
* [KH] we can use couchbase for this (explains to Jack a bunch of technical stuff).
* [JL] what about foreign keys?
* [KH] not sure
* [JL] [HS] [KH] → yeah postgres is fine

* [JL] Data Dump update:  data dump done only took 10 minutes 
* [HS] where is data
* [JL] in `data/..` something or other on same machine
* [KH] [HS] ask if can put it in second location
* [JL] has server he can put it on. **Cron job once a week on the second location. Data dump once a day in saclay.**

* [KH] Made the meta broker!

Kafka stream into giant spark dataframe that keeps 24 hours of stream in there. 

Join the spark dataframe on itself to do the matching: "For each row, give me all the rows that are within X arcseconds"
And it runs in batches so everything comes in the last say 1 second batch will cross match to the last 24h!

Matches get spit out into a second kafka stream.
**When get a new cross survey hit we sent a new hopscotch alert**

Scale test: 
* 2 million per survey for 3 surveys → 6 million 
* 60 thousand matches between 2
* 10k matches between 3

**RUNS IN SECONDS (Caveat: 128  cores 256GB RAM)** 

Can keep like a week worth of detections!

* [KH] can provide stuff in hawaii because he’s got a server that’s doing anything

* [HS] can make filter for kyle remove the BS VS and AGN: Make a little snippet of code to listen to it? 
* [KH] Can help to create streaming for ATLAS if we don't have human resources.
* [KH] Chris can fund one international travel for Kyle to come over to Oxford for the spring



# 2025-11-24
**[JP]**  Julien Peloton |
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance

### :notebook: Agenda
* **[JL]** Update on TarXiv front end [[PR#45](https://github.com/tarxiv/tarxiv/pull/45)]
* **[JL]** Update on the integration tests and dev end [[PR#43](https://github.com/tarxiv/tarxiv/pull/43)]
* **[KH]** Update on Hopskotch [[PR#46](https://github.com/tarxiv/tarxiv/pull/46)](it works! anything else?)
* **[HS]** Idea to bring on LSST alerts without overwhelming TarXiv + linking to lasair VRA 
* **[HS]** [related] upcoming meeting (thursday) with other transient teams to coordinate
* **[HS]** [related] Trying to get cash to bring kyle over
* **[ALL]** Look at issues and decide what to action and what to park for now.

### :white_check_mark: Agreed Actions Summary
:crab: 
- [x] [HS] Send JL source for code of nice sky maps
- [x] [HS] get in touch with Ken Smith to respond to KH query about ATLAS duplicate photometry
- [x] [HS] to report on meeting with the meta-broker and marshall teams. 
- [x] [JL] Redeploy TarXiv

:penguin: 
- [ ] [KH] Help jack with the cone search optimisation

:snail: 
- [ ] [JP] Back up strategy for TarXiv?

### Complete Minutes
* [JL] Front end first draft complete but the cone search is not optimised and the plotting for the cone search result could be more visually intuitive. [KH] said he can help optimise cone search. [HS] said she can provide some code for skymap.
* [JL] integration test done. The image is publicly available and everyone in the meeting agreed there was no objection with that.  
* [KH] hopscotch kafka stream works. When we get a new object it sends out the whole object meta. When  we do our daily pulls, update will be sent for only the sub-fields that are update or new (e,g. New ztf or atlas name). Pipeline not working right now because some stuff broken but [KH] to fix it and send it running again.
* [KH] anomaly in TNS between discovery date and report date (sometimes there is an early, spurious or not, discovery and so the name in TNS can be a few years older than the recent report). Keeping the OG year and name for the identification and [KH] has added a field so can record the new name if there is one
* [KH] - bug report on atlas [I#48](https://github.com/tarxiv/tarxiv/issues/48). [HS] to ask Ken Smith. What’s dup, why are there different dets. Need to be able to tell kyle which ones to use. 
* [JL] - question on front end to [JP]: should we base everything on rest api? JP: Yes, so user knows what behaviour to expect from the API (if more stuff doable on front end people will ask why not doable programatically)
* [HS] Reported on conversation with Stephen Smartt: getting the ATLAS stream pre-TNS possible but getting sub 5 sigma threshold alerts not possible in short/medium term because we simply don't calculate it. 
* [HS] Proposed discussing how we can start ingesting LSST data. Maybe can use bots (VRAs) being made for Lasair to pre-filter stream and then think how TarXiv can be intermediary between data brokers and Marshalls. Meeting on Thursday with ESO marshals and meta-broker team. [HS] to report on this discussion to see where TarXiv fits in. 
* [JP] keen to stick to TNS for now because the alerts are currently very poor quality.
* [KH] By February they want to ingest form hopscotch, parse the alert and use it to feed the queue of their telescope and automatically trigger spectroscopic follow-up. (re-marshalling and having TarXiv as a staging step). [KH[ suggests splitting the db so we have TarXiv and staged alerts. 
* [KH] mentioned how his ambition is to do cross-matching of subthreshold alerts and leverage astro Sparks. [HS] mentioned that this cross-matching is the ambition of other teams and we need to make sure we don't duplicate efforts. 
* [HS] asked again about scaling compute in the era of LSST. [JP] said it's defo not a problem. Maybe worth having clones of the front end in other parts of the world to avoid latency. [KH] can host one from Taiwan. 
* [JP] Expanded our instance in the Saclay cloud (64Gb of RAM now!). [JL] to re-deploy
* [JL] will do JSON data dump asap
* [JP] will think about proper back up strategy over the Xmas period. 


# 2025-08-06
**[JP]**  Julien Peloton |
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance

### :notebook: Agenda
* **[JL]** Jack Update on email client
* **[KH]** Status update [Issue #29](https://github.com/tarxiv/tarxiv/issues/29)
* Other updates

### :white_check_mark: Agreed Actions Summary
- [x] Will go for the IMAP solution JL found for Gmail. If rate limiting an issue, use 1-day digests for TNS (HFS can show JL how to set that up) 
- [x] KH to move the couchbase data to `/data` and symlink the new location so that we use the mounted volume 
- [x] JP to send KH invite for Saclay visit
- [x] KH to email HFS dates of travel to paris
- [x] JL and HFS to talk to OxRSE and Schmidt to get him to Institut pascal (contact fabian if get green light)
- [x] JP to send JL examples of DASH for a starter front end

### Complete Minutes
* [KH] added [JL] to 2fA
* [KH] mention the rate limiting as potential problem wit Gmail but [JL] says IMAP might not have rate limit. 
* [HFS] points out TNS won't be my main source of transients anyway to email won't be a big deal in future. 
* [JP] suggests for now could also use a 1 day digest

* [KH] update: 
   - Added docker for the ELK stack. 
   - Writing a pipeline dashboard (pipeline ingest) and also an API dash with metrics on who's querying what from where.  
   - Right now the docker stuff is for CI and us but our stuff is running on the hardware. 
   - Reran the bulk pull of TNS might need one more pull to get the whole thing. 
   - Live ingest will run again soon (there is one bug Kyle is tracking) 
   - "PullActive" cron job something to run daily to get LC every day for 60 days (can change number and get less regular check ups later). 
   - Cron job not yet installed on machine because of one last bug to fix. Will install when that works. 

* [JP]: need to move the data (couchbase etc) to the mounted volume (200BG) not the local volume (much smaller and just for code essentially)
* [KH]:  can move to /data and use symbolic links to make sure everything works. 
* Update on [Issue #29](https://github.com/tarxiv/tarxiv/issues/29) - [KH] to check but thinks he fixed that. 

* front end: [JL] to look at after email sorted. [JP] recommends DASH. will send jack examples. 

# 2025-06-17
**[JP]**  Julien Peloton |
**[JL]** Jack Leland |
**[KH]** Kyle Hart |
**[HS]** Heloise Stevance

### :notebook: Agenda

* Introductions
* **[JL] Update** on email client research - what's the plan? - (Issue [#19](https://github.com/tarxiv/tarxiv/issues/19))
* **[JP] Update** TNS Error 403 (Issue [#25](https://github.com/tarxiv/tarxiv/issues/25))
* **[HS] Update** Tarxiv-notebook API tutorial created (see [Notebook repo](https://github.com/tarxiv/tarxiv-notebooks/blob/main/tarxiv_api.ipynb))
* :sun_with_face: July Priorities:
   - [JL] email client (+ start looking at front end if time?) 
   - [HS] Start making science notebooks using the API (Second part of July)
* Upcoming unavailabilities:
   - [HS] away from now until mid july (EAS then Holiday) 

### :white_check_mark: Agreed Actions Summary 
- Option 1, the whole mail box, is the best option for us.  Jack will compare and contrast the options
- Containerisation of services (but not data) should be done and done early. Email client (first), API, front end.
- Give up on the TNS unit test for CI as they won't change their policy. (Closed Issue [#25](https://github.com/tarxiv/tarxiv/issues/25))

### :dodo: To Do in the next month

- [ ] [JP] Finish the unit tests - Issue [#21](https://github.com/tarxiv/tarxiv/issues/21)
- [x] [JL] Explore the mail client options and get a prototype working - Issue [#19](https://github.com/tarxiv/tarxiv/issues/19)
- [x] [KH] Complete Issue [#28](https://github.com/tarxiv/tarxiv/issues/28) and add extra features to contextual info, and start big TNS import

On back burner for now: Front end. 

### :writing_hand: Complete Minutes

#### Email client update
[JL] There are three possibilities
1. We can set up a whole mail box which is heavier duty to receive and send emails and have an interface to check the emails
2. Just have a receiving library that receives emails and puts them in db
=> both need a TNs confing on server that can be fiddly (but kyle said later we have the TNS config)
3. Still use gmail but downgrade security but might not be able to do this. OAuth flow can be removed from dev account or something. 

[KH] Problems on the gmail:
1. Can no longer remove oauth flow
2. Rate limiting is the biggest problem with gmail

Prefers the mail box but the second option could be a workable minimum viable product as all we're doing is receiving email and reading with beautiful soup. 
Although we will have a problem if the parser goes down and we don’t have the email inbox then we MISS things (with option 2).

[JL] There are a few easy prepackaged options we can use with docker. 
→ would be good to set up docker 

[KH]→ why need docker for the emails?

[JL] → it simplifies the installation and the maintenance of it. 

[KH] → prefers to avoid docker. We can ask Julian for his thoughts? K prefers using docker only for testing. 

[JL] strongly disagrees → docker is maintainable and scalable. Get onboard docker as soon as possible. 

[HS] → ask Julien’s thoughts on getting on docker asap and how he keeps fink together and scalable. 

[HS] → back to JLs points on mail boxes: so There are a few options open source mail boxes?

[KH] → so long as not rate limited that’s good

[JL] → will compare and contrast options

:white_check_mark: **[AGREED ACTION]: Option 1, the whole mail box, is the best option for us.  Jack will compare and contrast the options**

#### TNS 403 error update
[JP arrives]

[JP] - TNS blocks everything from GH because afraid of bots and they will not change this. We can just not do the TNS test on GH. 

[HS] - brings up the docker thing, starts explaining then passes to JL

[JL] - docker is industry standard for this kinda stuff so if we start dockerizing asap it makes scaling much easier in the future

[JP] - agrees, **mentioned kubernetes -- k8s**

[KH] - no reason for us to horizontally scale the database. Docker adds a layer between the data and the server. 

[HS] - we will want to scale eventually (LSST, LS4, other surveys like BlackGem GOTO, non optical data) so worth considering. 

[HS] - asks Julien about Fink experience on scaling. 

[JP] - there’s two important things: **scaling and maintaining**:

In Fink they started with no conterisation. Then started adding it to the pipeline.
There is a difference between a service which is contenerised which is easy to maintain and easy to test with continuous integration
The data is NOT contanerised. 

[JL] - contenarise the services but not the data is good

[KH] - thumbs up 

:white_check_mark: **[AGREED ACTION] - Containerisation of services (but not data) early. Email client (first), API, front end.** 

[HS]: what gonna be working on next?

[KH]: adding other field for the additional metadata, including non detections from ZTF, then will do the first bulk TNS pull - after than can start throwing together notebooks

[JP]: will keep writing tests an documentation 

[HS]: Away but will get back in touch with JL as soon as holiday finished mid-july. 

Note: If we have an MVP then Julien can negotiate bigger sources. 
[KH]: compute resources - we’ll need loads of cores but not a lot of terabytes. 

一
At some point [HS] reported on the jupyter notebooks




----

# 2025-06-03

### :notebook: Agenda 
* [PR #22](https://github.com/tarxiv/tarxiv/pull/22)
* :brain: Reminder to not push API keys on GH - this is an open repo!
* [HFS] How are the metadata from different sources aggregated after every pull of data?

* [KH] Once we settle metadata, windows, and integrate you guys' feedback I can start bulk pulls
   - What type of "science" test do we want to do before this?
      * Grab LC data from database:
         - By name
         - By date + type + filter
      * Other?

* Prioritize ToDo:
   - Front end
   - Create email client to replace the Gmail 

I am onboarding Jack (RSE) next week **we need to split tasks** and see what would be best for him to work on first.
Julien needs to give him access to DB. I can give him access to the TarXiv Org. 

### :writing_hand: Minutes
Kyle (K), Julien (J), Heloise (H)

**[J]** found the problem with the GH secrets, it's to do with the paths. 
**[K]** If GH secrets annoying we can use a closed repo for our config files instead of env. variables. J to fix issues with [PR #26](https://github.com/tarxiv/tarxiv/pull/26) - if not done in next couple days, review K's idea of a separate repo

**[H]** Email client seems to be the next priority - K and J agree. H will onboard Jack Leland next week and ask him to look at this. H needs to Email J to introduce Jack to get him access to the dev server

**[K]** has an additional collaborator who is a classic astronomer (Hawaii based). He gave science feedback, K to write down that feedback on the wiki (or add the lad to the tarxiv org and ask him to do it) so we have long term access to it.

**[J]** wants to create CI that includes a test database deployment but not familiar with Couchbase. K says couchbase is very GUI based but can look into it.

**[K]** had some science questions:
- :question:  To J: does ZTF not give nondets? [J]: yes but only after detections come through. For cone search can use `withupperlimits`. See issue [#28](https://github.com/tarxiv/tarxiv/issues/28)
- :question:  To H: does ATLAS transient web server not provide FWHM? [H]: yes it does under the keys ``['lc']['major']`` also minor and phi. H to open a discussion on GH so we can talk about it
- :question:  To H: in the sherlock crossmatches, clarification on ``distance`` (that's distance between us and host, not between source and host) and ``catalogue_id`` which is where the name of the source in its home catalogue can be found, rather than some Sherlock internal ID

**[H]** on comms - will start mailing list. Rest of comms can be centralised on GH. 

**[K]** will add flag for most recent mag (per filter) 

**[K]** aliases are numbers and not very readable - annoying. Can we just use strings? H pointed out it's the OAC schema, there may be a reason. J said likely for speed in the DB. K suggested we services view in the API that returns a source that is human readable. H opened issue [#29](https://github.com/tarxiv/tarxiv/issues/29)

**[K]** asked if it would be part of the plan to include non optical data e.g. Swift. H said yes, when scaling up. We should talk about Fabian and astrocolibri folks when designing the scale up to see what we want to add. 

**[J]** said can start looking at front-end. 

### :dodo: To Do 
- [x] [J] to fix issues with [PR #26](https://github.com/tarxiv/tarxiv/pull/26) - if not done in next couple days, review K's idea of a separate repo
- [ ] [K]  Write down the science feedback on the wiki (or add the lad to the tarxiv org and ask him to do it)
- [x] [K] Look at couchbase doc to see if can set up mini DB from CL
- [x] [H] Create Mailing List
- [x] [H] onboard Jack Leland next week and ask him to look at email server
- [x] [H] Email J to introduce Jack to get him access to the dev server
- [x] [H] Open discussion on tarxiv org with definitions of major, minor, phi and how calculated
   * See [Discussion here](https://github.com/tarxiv/tarxiv/discussions/30)
---


# 2025-04-23
Kyle (K), Julien (J), Heloise (H)

### :notebook: Agenda
* [PR15](https://github.com/tarxiv/tarxiv/pull/15)
* Is OAC Schema good for everyone?

### :writing_hand: Minutes
H: presented the OAC schema and [PR15](https://github.com/tarxiv/tarxiv/pull/15). 

K: The object document (summarising the core data of the object such as ra, dec, metadata and _sources_) will be decoupled from the lightcurve document.
 * The max size of a document is 20 megabyte. We will have to be careful not to reach that
 * It is extra load to do subqueries on the documents so if someone just wants to know if something exists in DB or fetch all type II then if we don't decouple the docs we will fetch _everything_ including LC data every time. 

Otherwise HKJ **approve OAC Schema**. The `photometry` key will be decoupled in a separate document.

K: **New Agenda Point. Email credentials** through Gmail are a bit of a pain and we will need an alternate solution for production. 
Right now every time we restart the process someone has to manually open a browser and click accept. 
K: suggested that we create our own email client server to get the TNS emails. 
J: volunteered to look into that.
HKJ agree this is more of a meidum term thing and for testing now Gmail is fine. 

K: Refactoring the `lightcurves.py` code to be more Object Oriented would be good to abstract away annoying things and make it easier to grow later. Create a TarXiv_LC Object and have different method for different sources (ZTF, ATLAS, etc…) 

K: **New Agenda Point. Other Metadata** like redshift etc... what other bits of information do we want to put in the `Object document`? 
J: Should start barebones and expand later
H: Sherlock can get big quick but useful
K: **Could create a separate Sherlock Collection**
H: Great idea but later and would do that within the ACME collaboration framework. 

H: **New Agenda Point. Testing** not clear how works. 
J: explained that just running the file where the ``>>>`` tests are should work
K: more expanded tests needed to test server interactions etc.. 

### :dodo: To Do 
HKJ agreed on the followin TODO list:
- [x] K Update the TarXib_DB object to abide by the Schema
- [x] H send clear details of the schema
- [x] J create mapping ZTF to Tarxiv photometry doc 
- [x] K: decouple the collections 
- [ ] J: email client alternative [Low Priority]
- [x] K: Refactor lightcurves.py to be OO so easier to expand [Low Priority right now]

Added by H when writing notes;
- [x] Approve [PR15](https://github.com/tarxiv/tarxiv/pull/15) before K does refactoring. 

H will poke at the end of the week and through next week. 


