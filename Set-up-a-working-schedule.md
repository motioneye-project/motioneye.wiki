The "**Working Schedule**" defines the time when MotionEye should be detecting motion. It supports one schedule per day, for each day of the week (Monday to Sunday).

Each schedule consists of a "from" and "to" time on when the motion detection rule applies. The "from" time must be smaller than "to" time.

### Examples:

To detect motion from 08:00 to 18:00, configure:
- from: 08:00
- to: 18:00
- detect motion: During working schedule

To detect motion from 18:00 to 08:00, configure:
- from: 08:00
- to: 18:00
- detect motion: Outside working schedule