## Requirements

You must be using:

- Rails 4.2+
- [Sidekiq](http://sidekiq.org)
- [Heroku Scheduler](https://elements.heroku.com/addons/scheduler)

Both Active Job and Sidekiq::Worker classes can be queued by the scheduler.

## Installation

Add this line to your application's Gemfile:

```ruby
gem "simple_scheduler"
```

And then execute:

```bash
$ bundle
```

## Create the Configuration File

Create the file `config/simple_scheduler.yml` in your Rails project:

```yml
# Global configuration options and their defaults. These can also be set on each task.
queue_ahead: 360 # Number of minutes to queue jobs into the future
tz: nil # The application time zone will be used by default

# Runs once every week on Saturdays at 12:00 AM
weekly_task:
  class: "WeeklyJob"
  every: "1.week"
  at: "Sat 0:00"
  tz: "America/Chicago"
```

[Configuration Options]()

## Set up Heroku Scheduler

Add the rake task to Heroku Scheduler and set it to run every 10 minutes:

```
rake simple_scheduler
```

![Heroku Scheduler](https://cloud.githubusercontent.com/assets/124570/21104523/6d733d1a-c04c-11e6-89af-590e7d234cdf.gif)

It may be useful to point to a specific configuration file in non-production environments:

```
rake simple_scheduler["config/simple_scheduler.staging.yml"]
```