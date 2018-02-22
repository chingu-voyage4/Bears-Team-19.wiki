# Proposed Agenda
Date:  22 Feb 2018

## Process and workflow
* Review selected project
* Define goals and vision
    * examples of what other teams have done
        * https://github.com/faahim/Geckos-Team-3/wiki/Goals-and-Expectations
* Decide communication workflow
    * frequency of team stand-ups (meetings)
    * how do we communicate & ask for help/advice between stand-ups?
        * use Discord in audio mode in the background?
        * discuss on team channel
        * ask for help in #code-help
        * other ideas?
* Discuss development tools
    * Agile board: We have a [Waffle board](https://waffle.io/chingu-voyage4/Bears-Team-19/join)
    * style guide: [Airbnb](https://github.com/airbnb/javascript/)?
    * Linter: [ESLint](https://eslint.org)?
    * Unit testing: [Jest](https://facebook.github.io/jest/)? (included with `create-react-app`, no or little set up)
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

## Appendix 1: Free database plans in Heroku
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

## Appendix 2: To be addressed later
### Design the User Interface
* How do we do this? Tools, designer
* At what point does it make sense to try and design a good-looking interface (as opposed to a functional one)?

### Organise development environment
* install and configure development tools
* create skeleton app
    * to have file structure ready so we can work in parallel
    * We can follow the process shown in https://daveceddia.com/create-react-app-express-backend/ which uses:
        * `express-generator`: generates the express file structure
        * `create-react-app`: creates a standard React file structure that we can include in a `client` folder to work with Express

### Write contributor guide
* how to install the development tools
* how to set up the project locally
* the development workflow
    * git and Waffle workflow
    * how to use the development tools

# Meeting Notes
To be written after the meeting