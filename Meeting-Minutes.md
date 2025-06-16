## 2025-06-17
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


----

## 2025-06-03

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


## 2025-04-23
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


