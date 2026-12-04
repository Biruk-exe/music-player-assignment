# Playlist Engine

A small, dependency-free Python library that models a music playlist using three classic linked-list data structures. It is built for learning and comparing how singly, doubly, and circular linked lists behave in a realistic scenario.

## Features

- **Three playlist types** with the same core API:
  - `SinglyPlaylist` – forward-only navigation
  - `DoublyPlaylist` – forward *and* backward navigation
  - `CircularSinglyPlaylist` – playback wraps from the last song back to the first
- **Validated `Song` objects** (ID, title, artist, album, duration)
- Add, insert at a position, remove by ID, search by title (case-insensitive)
- Track a "current song" pointer and move through the playlist
- Total playlist duration and in-place playlist reversal
- Human-readable `last_message` on each playlist describing the result of the latest operation

## Requirements

- Python 3.6+ (uses f-strings and type hints)
- No third-party packages

## Project Structure

| File | Description |
| --- | --- |
| `playlist_engine.py` | Core library: `Song`, node classes, and the three playlist classes |
| `test_playlist.py` | Test file (currently empty) |
| `demo.py` | Demo script (currently empty) |

## Quick Start

```python
from playlist_engine import Song, DoublyPlaylist

playlist = DoublyPlaylist()

playlist.add_song(Song(1, "Song A", "Artist 1", "Album X", 210))
playlist.add_song(Song(2, "Song B", "Artist 2", "Album Y", 180))
playlist.insert_song(1, Song(3, "Song C", "Artist 3", "Album Z", 240))  # goes between A and B

print([s.title for s in playlist.display_playlist()])  # ['Song A', 'Song C', 'Song B']
print(playlist.current_song().title)                   # 'Song A'

playlist.next_song()                                   # moves to 'Song C'
playlist.previous_song()                               # back to 'Song A'

print(playlist.total_duration())                       # 630
print(playlist.search_song("song b"))                  # [<Song object>]

playlist.remove_song(2)                                # True
playlist.reverse_playlist()
print(playlist.last_message)                           # 'Playlist reversed.'
```

## API Reference

### `Song(song_id, title, artist, album, duration)`

| Field | Rule |
| --- | --- |
| `song_id` | `int` or non-empty `str` (booleans are rejected) |
| `title`, `artist`, `album` | Non-empty strings |
| `duration` | Positive `int` (the unit is not enforced; seconds is the natural choice) |

Invalid input raises `ValueError`.

### Playlist methods

All three playlist classes share these methods:

| Method | Description | Returns |
| --- | --- | --- |
| `add_song(song)` | Append a song to the end | `None` |
| `insert_song(position, song)` | Insert at `0 <= position <= size` | `None` |
| `remove_song(song_id)` | Remove the song with this ID | `True` if removed, `False` if not found |
| `search_song(title)` | Case-insensitive exact title match | List of matching `Song`s |
| `current_song()` | The song currently pointed to | `Song` or `None` |
| `next_song()` | Move to the next song | The new current `Song`, or `None` if empty |
| `display_playlist()` | Songs in order | List of `Song`s |
| `total_duration()` | Sum of all song durations | `int` |
| `reverse_playlist()` | Reverse the order of the playlist | `None` |

`DoublyPlaylist` additionally provides:

| Method | Description |
| --- | --- |
| `previous_song()` | Move to the previous song |

### Attributes

Each playlist exposes `head`, `tail`, `current`, `size`, and `last_message`.

## Behavior Differences Between Playlist Types

| Behavior | `SinglyPlaylist` | `DoublyPlaylist` | `CircularSinglyPlaylist` |
| --- | :---: | :---: | :---: |
| `next_song()` at the last song | Stays put | Stays put | Wraps to the first song |
| `previous_song()` | Not available | Available (stays put at the first song) | Not available |
| `reverse_playlist()` | Re-links `next` pointers | Swaps `next`/`previous` on each node | Re-links and restores the circle |

## Error Handling

| Situation | Result |
| --- | --- |
| Adding or inserting something that is not a `Song` | `TypeError` |
| Adding or inserting a song whose ID already exists | `ValueError` |
| Insert position outside `0..size` (or not an integer) | `IndexError` |
| Removing an ID that does not exist | Returns `False`; `last_message` explains |
| Navigating an empty playlist | Returns `None`; `last_message` is `"Playlist is empty."` |

## Notes on Behavior

- The first song added to an empty playlist automatically becomes the current song.
- If the current song is removed, the pointer moves to the following song, or to the previous one if the removed song was last (circular playlists move to the next song, wrapping if needed).
- Removing the final remaining song resets `head`, `tail`, and `current` to `None`.
- Reversing a playlist does not change which song is current.
- Song IDs are unique within a playlist, which is checked by scanning the list, so `add_song` and `insert_song` run in O(n).

## Time Complexity

| Operation | Singly | Doubly | Circular |
| --- | :---: | :---: | :---: |
| `add_song` | O(n)* | O(n)* | O(n)* |
| `insert_song` | O(n) | O(n) | O(n) |
| `remove_song` | O(n) | O(n) | O(n) |
| `search_song` | O(n) | O(n) | O(n) |
| `next_song` / `previous_song` | O(1) | O(1) | O(1) |
| `total_duration` / `display_playlist` | O(n) | O(n) | O(n) |
| `reverse_playlist` | O(n) | O(n) | O(n) |

\* Linking at the tail is O(1); the duplicate-ID check makes the whole call O(n).

## Running Tests and the Demo

`test_playlist.py` and `demo.py` are currently empty. Once they contain code, run them from the project folder:

```bash
python demo.py
python -m unittest test_playlist.py   # if the tests use unittest
# or
pytest test_playlist.py               # if the tests use pytest
```
