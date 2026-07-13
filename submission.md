In this application, there are several main files that handle the majority of the logic and functionality of the app. The app itself consists of app.py, models.py, routes/, and services. The logic is handled by the services and the endpoints are handled by the routes. 

Models.py is a SQLAlchemy data schema for the app. There are seven model classes within this file, which are User, Tag, Song, ListeningEvent, Rating, Playlist, and Notification. 
- User describes a member and the table tracks the username, email, listening streak, when last listened at, ratings shared, listening events, notifications, playlists, and friends. The table also includes various relationships in relation to the user.
- Tag describes a label that is attached to songs. 
- Song describes a track shared by a user with information related to that specific track.
- ListeningEvent is a log entry recording that a user listened to a specific song at a specific time.
- Rating is a unique score from 1-5 that a user gives to a song.
- Playlist describes a naamed collection of songs created by a user. 
- Notification is simply a message sent to a user.

Data Flow: 
User listens to a song: POST /<song_id>/listen in routes/songs.py calls record_listening_event(user_id, song_id). Update_listening_streak would be used after update the streak count.

REPRODUCING BUGS:
Issue #1 — My listening streak keeps resetting

Reported by: kenji

I listen to something on Mixtape every single day — I haven't missed a day in weeks. On Saturday night my streak was at 12. Sunday morning I played a song like always, checked my profile, and my streak said 1. This is the second time it's happened, and both times it was a Sunday. Listening again on Monday bumped it to 2, so it's counting again — it just threw away my whole streak.

Steps I took:
- Listened to a song every calendar day, including Saturday.
- Listened again Sunday morning and checked my streak (GET /users/<my_id>/streak).

Expected: streak goes from 12 to 13 — I listened on consecutive days. Actual: streak shows 1, as if I'd skipped a day.

Reproducing: This error that Kenji ran into was simply the streak number not updating correctly when the day reaches Sunday. It resets to 1 instead of incrementing. To reproduce the error, I followed the steps that Kenji mentioned in his 

Bug Fix for Issue #1:
The faulty logic was in update_listening_streak() in services/streak_service.py. The branch that increments the streak on a consecutive day had an extra condition tacked on:
    elif days_since_last == 1 and today.weekday() != 6:
        user.listening_streak += 1

In Python, datetime.weekday() returns 6 for Sunday. So whenever "today" was a Sunday, the increment branch was skipped even though the user had listened the day before (Saturday). Control then fell through to the else branch, which resets the streak to 1. That is exactly why Kenji's streak was wiped every Sunday morning and then started counting again from Monday. This extra weekday check has no basis in the streak rules — a consecutive day is a consecutive day regardless of which day of the week it is.

The fix was to remove the "and today.weekday() != 6" clause so the branch simply increments whenever exactly one day has passed.
Issue #2 — Friends Listening Now shows people from yesterday

Reported by: nova

"Friends Listening Now" is supposed to show me what my friends are playing right now — or at least what they've played today. This morning around 9am it showed darius "listening now" to a song he told me he played at 11pm last night, before he went to bed. He hadn't opened the app all morning. Stuff from yesterday evening keeps hanging around in the feed until the same time the next day.

Steps I took:
- Opened my feed in the morning (GET /feed/<my_id>/listening-now).
- Cross-checked with darius: his last listen was the previous night.

Expected: only friends who have listened today appear. Actual: friends whose last listen was yesterday evening still show up the next morning.

Bug fix for issue #2:
The faulty line was in the cutoff mentioned in get_friends_listening_now(). I changed the cutoff to mean the start of today instead of 24 hours ago. This means that anything played today will be included. 

Issue #3 — The same song keeps showing up twice in search

Reported by: simone

When I search, some songs come back two or even three times — identical entries, same song. I searched "Anthem" and Crown Heights Anthem by Borough Kings showed up three times in the results. Other songs only show up once. Nothing about the duplicates looks different; it's just the same result repeated.

Steps I took:
- Searched for a song (GET /songs/search?q=Anthem).
- Counted the results.

Expected: each matching song appears exactly once. Actual: some songs appear once, others two or three times, for a single-song match.


Bug fix for issue #3:
The query did an outerjoin with song_tags againstt the song-tags join table. Because a song can have multiple tags, the join produces one row per (song, tag) pair. This means that a song with 3 tags came back as 3 identifcal song rows while a song with one tag appeared only once. This was fixed by removing the unnecessary outerjoin so that the query returns one row per matching song. 