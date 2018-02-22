# Proposed Agenda
Date:  22 Feb 2018

## Process and workflow
* Review selected project
* Review/Set Goals, vision and schedule
  * *look into how other teams have done this*
* Decide communication workflow
    * frequency of team stand-ups (meetings)
    * how do we communicate / ask for help / advice between stand-ups?
        * use Discord in audio mode in the background?
        * discuss on team channel
        * ask for help in #code-help
        * other ideas?
* Discuss development tools
    * Agile board: We have a [Waffle board](https://waffle.io/chingu-voyage4/Bears-Team-19/join)
    * style guide: [Airbnb](https://github.com/airbnb/javascript/)?
    * Linter: [ESLint](https://eslint.org)?
    * Unit testing: [Jest](https://facebook.github.io/jest/)? (comes with create-react-app, no or little set up)
* Refine the stack
    * CSS: do we use Bootstrap? SASS? other?
    * Hosting: what are the free options? How do they affect the RDMS we choose?
        * Heroku offers free plans including for databases (see appendix)
        * other?
    * Choose RDBMS (or NoSQL if more appropriate)

## MVP
* make list of features (with user stories)
* sort features into groups
    * must have (will be in MVP)
    * future work (to add if we finish early)

## Other
* Decide date of next meeting (Ideally Monday, to decide what goes in sprint 1)

## Questions and things to plan for after this meeting: 
* design UI
* decide on file structure
We can follow the process shown in https://daveceddia.com/create-react-app-express-backend/ which uses:
    * express-generator: generates the express file structure
    * create-react-app: creates a standard React file structure that we can include in a `client` folder to work with Express
* To do
    * choose style guide
    * configure linter
    * write contributor guide
    * write skeleton app
        * to have file structure ready so we can work in parallel
        * also write set up guide
        * I can set up a basic server with Node and Express
            * need to see how to include React
                * is it just included like a normal library?
                * is there anything I should know?

## Appendix: Free database plans in Heroku
https://www.heroku.com/free
* free plans: PostGres, Redis
    * Heroku PostGres free plan
        * rows: 10K
        * concurrent connections: 20
        * PGBackups: 2 retained
        * rollback: 0 s (not sure what that means)
* add-ons with free plans: Redis, MongoDB, MySQL, Neo4j Graph
    * ClearDB MySQL: Ignite plan
        * DB size: 5 MB
        * connections: 10
        * nightly backups
    * JawsDB MySQL: Kitefin plan
        * RAM shared
        * storage: 5 MB
        * connections: 10
        * backup retention: 1 day

# Meeting Notes
To be written after the meeting