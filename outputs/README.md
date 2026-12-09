## Forecast check

I downloaded the Kansas City 311 data on 2026-11-24 and trained the model only on
data through the week of 2026-11-16. It forecasts core request volume (everything
except animal services and snow) for the 8 weeks starting 2026-11-23 through the
week of 2027-01-11. I saved the forecast unchanged in `outputs/` and committed it
on 2026-12-09. Some of those weeks had already passed by then, so the cleanest
forward test is the weeks that start after the commit date. The earlier weeks
were still unseen by the model, but they were already over.

Results will be added after the forecast period ends (mid-January 2027).