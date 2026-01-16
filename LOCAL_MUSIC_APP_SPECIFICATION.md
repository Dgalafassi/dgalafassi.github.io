# LOCAL MUSIC DISCOVERY APP - LLM IMPLEMENTATION SPECIFICATION

## PROJECT OVERVIEW

**App Name**: LocalBeats (or similar)

**Core Concept**: A mobile-first application with an interactive 3D globe interface where users discover and play music from local artists based on geographic location. Users can explore any location on Earth, generate curated playlists of local music, control Spotify playback in the background, star favorite tracks, and save custom playlists.

**Target User**: Music enthusiast who wants to discover authentic local music from different regions around the world.

**Platform**: Cross-platform mobile app (iOS & Android)

---

## TECH STACK

### Frontend (Mobile App)
- **Framework**: React Native with Expo
- **Language**: TypeScript
- **State Management**: Redux Toolkit
- **Navigation**: React Navigation
- **Map/Globe**: React Native Maps or Mapbox GL
- **HTTP Client**: Axios
- **Storage**: AsyncStorage for local data persistence

### Backend (API Server)
- **Runtime**: Node.js
- **Framework**: Express
- **Language**: TypeScript
- **Database**: PostgreSQL with PostGIS extension (for geospatial queries)
- **Caching**: Redis (for queue caching and rate limiting)
- **Task Scheduling**: Node-cron (for periodic data updates)

### External APIs
1. **Spotify Web API** - Music playback control, track metadata, playlist creation
2. **MusicBrainz API** - Artist location data and metadata (primary source)
3. **Nominatim API** (OpenStreetMap) - Reverse geocoding (coordinates ↔ city names)
4. **Bandcamp** - Web scraping for indie/local artist data (Phase 6)

### Infrastructure
- **Development**: Docker Compose (PostgreSQL + Redis)
- **Version Control**: Git

---

## SYSTEM ARCHITECTURE

### High-Level Flow
```
USER DEVICE
    ↓
MOBILE APP (React Native)
    ↓
BACKEND API (Express Server)
    ↓
┌─────────────────┬──────────────────┬─────────────────┐
│                 │                  │                 │
DATABASE      REDIS CACHE    EXTERNAL APIs
(PostgreSQL)                 (Spotify, MusicBrainz)
```

### Data Flow
1. User opens app → App detects GPS location
2. App sends location (lat/lng/radius) to backend
3. Backend queries database for artists in radius
4. Backend fetches Spotify track data for those artists
5. Backend returns 50-track queue to app
6. App controls Spotify playback via direct API calls
7. User stars tracks → stored locally
8. User saves playlist → app creates Spotify playlist via API

---

## CORE FEATURES SPECIFICATION

### Feature 1: Interactive Globe Interface

**User Experience:**
- App opens to a 3D globe view showing Earth
- Globe auto-zooms to user's current location with smooth animation
- User's location marked with a pin
- Circular radius overlay (default 100km) shown around location
- User can pan/drag globe to any location on Earth
- User can pinch-zoom to zoom in/out
- When user moves globe, "Search this area" button appears
- Tapping button generates music queue for that location

**Technical Requirements:**
- Request location permissions on first launch (iOS/Android)
- Use GPS for accurate location (fallback to IP-based if denied)
- Globe rendering must be smooth (60fps minimum)
- Support touch gestures: pan, pinch-zoom, rotation
- Display loading state during queue generation
- Handle edge cases: ocean locations, Antarctica, etc.

**UI Elements:**
- 3D globe with Earth texture
- Location marker/pin
- Radius circle visualization
- Zoom controls (optional)
- "Search this area" floating button
- Current location indicator

---

### Feature 2: Music Queue Generation

**User Experience:**
- User taps "Search this area" on globe
- Loading indicator shows "Finding local artists..."
- Within 5 seconds, queue of 50 songs appears
- Queue shows track list with:
  - Album artwork thumbnail
  - Track name
  - Artist name
  - Duration
  - Star button
- First track highlighted and ready to play
- User can scroll through entire queue
- Header shows location context: "Artists near [City, Country]"

**Backend Logic:**
1. Receive request: `{latitude, longitude, radius, count: 50}`
2. Query database for artists within radius using PostGIS geospatial query
3. If fewer than 10 artists found, automatically double radius and retry
4. For each artist, fetch 2-5 top tracks from Spotify
5. Shuffle artists to ensure variety
6. Compile 50 tracks total
7. Return track metadata array to app

**Track Metadata Format:**
- Spotify track ID
- Spotify URI (for playback)
- Track name
- Artist name
- Album name
- Album artwork URL (high res)
- Duration (milliseconds)
- Preview URL (30-second clip)
- Spotify link (web player URL)

**Error Handling:**
- No artists found: Show message "No artists found nearby. Try expanding your search."
- API errors: Retry with exponential backoff
- Network timeout: Show offline message

---

### Feature 3: Spotify Background Playback (Option B - Polling Method)

**User Experience:**
- User taps play button on queue
- If first time: Brief Spotify login (OAuth, one-time only)
- Music immediately starts playing through Spotify
- **User stays in your app** - no app switching
- Playback controls visible at bottom:
  - Play/Pause button
  - Skip/Next button
  - Progress bar with time elapsed/remaining
  - Current track info (artwork, name, artist)
- Current track highlighted in queue list
- When track ends, automatically advances to next track
- User sees real-time progress updates

**Technical Implementation:**

**OAuth Flow (First Time Only):**
1. User taps "Login with Spotify"
2. Opens Spotify authorization page
3. User grants permissions
4. App receives authorization code
5. Exchange code for access token + refresh token
6. Store tokens securely in device storage
7. Tokens valid for 1 hour, refresh automatically

**Playback Control Flow:**
1. User taps play → App sends `PUT /v1/me/player/play` to Spotify with track URI
2. App starts polling loop: Every 3-5 seconds, call `GET /v1/me/player`
3. Spotify returns current playback state:
   - `is_playing`: true/false
   - `progress_ms`: current position in track
   - `item.duration_ms`: total track length
   - `item.id`: current track ID
4. App updates UI with progress bar and time
5. When `progress_ms >= duration_ms - 1000` (1 second before end):
   - Increment queue index
   - Play next track immediately
6. Repeat polling loop

**Manual Skip:**
- User taps skip → Increment queue index → Play next track

**Pause/Resume:**
- User taps pause → Call `POST /v1/me/player/pause`
- User taps play → Call `PUT /v1/me/player/play`

**Required Spotify Scopes:**
- `user-read-playback-state`
- `user-modify-playback-state`
- `user-read-currently-playing`
- `playlist-modify-public`
- `playlist-modify-private`

**Token Management:**
- Access token expires after 1 hour
- Before each API call, check if token expired
- If expired, use refresh token to get new access token
- Store updated token automatically
- Handle 401 errors by refreshing token and retrying

**Requirements:**
- User must have Spotify app installed OR active Spotify session
- User must have Spotify Premium for full track playback
- Fallback: Free users get 30-second previews with "Upgrade to Premium" prompt

**Error Handling:**
- 403 Forbidden: User not Premium → Switch to preview mode
- 404 Not Found: Track unavailable → Skip to next track
- 429 Rate Limited: Wait and retry with exponential backoff
- Network errors: Show "Connection lost" message, pause playback

---

### Feature 4: Star Tracks & Save Spotify Playlist

**User Experience:**
- Each track in queue has a star icon (outline)
- User taps star → Icon fills (solid), track marked as favorite
- Tapping again un-stars
- Starred tracks persist across sessions
- Separate "Starred Tracks" screen shows all starred songs
- User can view starred tracks grouped by session/location
- "Save to Spotify" button at top
- User taps save → Dialog prompts for playlist name
- User enters name (or uses default: "LocalBeats - [Location] - [Date]")
- Playlist created on Spotify within 2-3 seconds
- Success message with link: "Playlist created! Open in Spotify"

**Technical Implementation:**

**Local Storage:**
- Store starred track IDs in AsyncStorage
- Data structure:
```
{
  "starredTracks": ["spotify:track:abc123", "spotify:track:def456"],
  "sessions": [
    {
      "date": "2026-01-16T10:30:00Z",
      "location": "Boston, MA",
      "radius": 100,
      "tracks": ["spotify:track:abc123"]
    }
  ]
}
```

**Spotify Playlist Creation:**
1. User taps "Save to Spotify"
2. App gets user's Spotify user ID: `GET /v1/me`
3. Create empty playlist: `POST /v1/users/{user_id}/playlists`
   - Body: `{name: "LocalBeats - Boston", public: false}`
   - Returns playlist ID
4. Add tracks to playlist: `POST /v1/playlists/{playlist_id}/tracks`
   - Body: `{uris: ["spotify:track:abc123", ...]}`
5. Show success with playlist URL
6. Optionally clear starred tracks after saving

**UI Elements:**
- Star button (toggle state)
- "Starred Tracks" screen (list view, same as queue)
- Playlist name input dialog
- Success/error toasts
- "Open in Spotify" deep link button

---

### Feature 5: Globe Exploration

**User Experience:**
- User drags globe to Tokyo, Japan
- Radius circle moves with center point
- "Search this area" button appears
- User taps button
- New queue generates with Tokyo artists
- User can play immediately
- User can continue exploring: Paris, Rio, Mumbai, etc.
- Each location generates fresh queue
- Previous queues discarded (unless tracks starred)

**Technical Requirements:**
- Globe panning must be fluid with no lag
- Update center coordinates continuously during drag
- Debounce API calls: Don't query on every pixel movement
- Only show "Search" button after drag ends (0.5s delay)
- Support rapid location changes without crashes
- Cache recent queries to reduce backend load

**Optional Enhancements (Post-MVP):**
- Show heatmap of artist density on globe
- Display city labels on zoom
- "Jump to" search: Type city name, globe flies there
- History of explored locations

---

## DATA SOURCES & INTEGRATION

### 1. MusicBrainz API (Primary Artist Data)

**What it provides:**
- Artist origin data (city, country, coordinates)
- Artist metadata (formation date, genres, etc.)
- Relationships to other databases (Spotify URLs)
- Free and open, community-maintained

**Usage:**
- Query artists by area name: `/ws/2/artist/?query=area:"Boston"`
- Get artist details: `/ws/2/artist/{mbid}?inc=url-rels+tags`
- Extract Spotify IDs from URL relationships
- Store results in your database for fast queries

**Rate Limits:**
- 1 request per second
- Must set User-Agent header: "LocalBeatsApp/1.0 (your@email.com)"

**Challenges:**
- No built-in radius search (only by city name)
- Solution: Import MusicBrainz data to your database, add coordinates, use PostGIS for radius queries

**Data Import Strategy:**
1. Download MusicBrainz database dump (recommended for production)
2. Import artist + area tables to PostgreSQL
3. Geocode city names to coordinates using Nominatim
4. Update weekly to get new artists

**OR (simpler for MVP):**
1. Query MusicBrainz API by city name
2. Geocode city names to coordinates
3. Store in your database with coordinates
4. Build up database over time as users explore

---

### 2. Spotify Web API (Playback & Metadata)

**What it provides:**
- Artist search and matching
- Top tracks per artist
- Full track metadata (name, album art, duration, etc.)
- Playback control endpoints
- Playlist creation

**Usage:**

**Backend (Server-to-Server):**
- Use Client Credentials flow for artist search/metadata
- App credentials: Client ID + Client Secret
- Token valid for 1 hour
- Endpoints:
  - Search: `GET /v1/search?q=artist:{name}&type=artist`
  - Top tracks: `GET /v1/artists/{id}/top-tracks?market=US`

**Mobile App (User-Specific):**
- Use Authorization Code flow with PKCE
- User grants permissions
- Endpoints:
  - Playback: `PUT /v1/me/player/play`
  - Current state: `GET /v1/me/player`
  - Pause: `POST /v1/me/player/pause`
  - Create playlist: `POST /v1/users/{user_id}/playlists`
  - Add tracks: `POST /v1/playlists/{playlist_id}/tracks`

**Rate Limits:**
- 30 requests per second
- Implement exponential backoff on 429 errors

**Error Handling:**
- 401 Unauthorized → Refresh access token
- 403 Forbidden → User not Premium, switch to previews
- 404 Not Found → Track unavailable, skip
- 429 Too Many Requests → Wait and retry

---

### 3. Nominatim API (Geocoding)

**What it provides:**
- Reverse geocoding: coordinates → city name
- Forward geocoding: city name → coordinates
- Free, open-source (OpenStreetMap)

**Usage:**
- Reverse: `GET /reverse?lat=42.36&lon=-71.05&format=json`
- Forward: `GET /search?q=Boston&format=json`

**Rate Limits:**
- 1 request per second
- Must set User-Agent header

**Use Cases:**
- Convert user's GPS coordinates to city name for display
- Convert MusicBrainz city names to coordinates for database storage

---

### 4. Bandcamp (Phase 6 - Future Enhancement)

**What it provides:**
- Indie and local artists not on Spotify
- Location tags from artist profiles
- Direct streaming (alternative to Spotify)

**Usage:**
- No official API → web scraping required
- Scrape location-tagged artist pages
- Store artist name, location, Bandcamp URL
- Attempt to match to Spotify by artist name
- If not on Spotify, link to Bandcamp player

**Technical Approach:**
- Use Python + BeautifulSoup/Scrapy
- Scrape responsibly (1 request per 2-3 seconds)
- Respect robots.txt
- Run scraper as scheduled job (weekly)
- Store results in separate `bandcamp_artists` table

**Legal Considerations:**
- Personal use only
- Don't republish data
- Provide attribution/links to original Bandcamp pages

---

## DATABASE SCHEMA

### PostgreSQL with PostGIS Extension

**Table: artists**
- `id` (serial, primary key)
- `name` (varchar)
- `musicbrainz_id` (varchar, unique)
- `spotify_id` (varchar)
- `location_city` (varchar)
- `location_country` (varchar)
- `location_coords` (geography point) ← PostGIS type
- `genres` (text array)
- `popularity` (integer)
- `last_updated` (timestamp)

**Indexes:**
- Spatial index on `location_coords` (GIST index for fast radius queries)
- Index on `spotify_id`
- Index on `musicbrainz_id`

**Table: bandcamp_artists** (Phase 6)
- Same structure as `artists`
- Additional field: `bandcamp_url`

**Table: queue_cache** (optional performance optimization)
- `id` (serial, primary key)
- `location_key` (varchar) - hash of lat/lng/radius
- `latitude` (decimal)
- `longitude` (decimal)
- `radius` (integer)
- `queue_data` (jsonb) - full track array
- `created_at` (timestamp)
- `expires_at` (timestamp)

**Key Query Example:**
```sql
-- Find all artists within 100km of Boston
SELECT name, spotify_id
FROM artists
WHERE ST_DWithin(
  location_coords,
  ST_SetSRID(ST_MakePoint(-71.05, 42.36), 4326)::geography,
  100000  -- 100km in meters
)
ORDER BY ST_Distance(
  location_coords,
  ST_SetSRID(ST_MakePoint(-71.05, 42.36), 4326)::geography
)
LIMIT 200;
```

---

## API ENDPOINTS SPECIFICATION

### Backend API (Express Server)

**Base URL:** `http://localhost:3000/api`

### POST `/queue/generate`

**Purpose:** Generate 50-track queue for given location

**Request Body:**
```json
{
  "latitude": 42.3601,
  "longitude": -71.0589,
  "radius": 100,
  "count": 50
}
```

**Response (200 OK):**
```json
{
  "tracks": [
    {
      "id": "abc123",
      "spotifyUri": "spotify:track:abc123",
      "name": "Song Title",
      "artistName": "Artist Name",
      "artistId": "artist123",
      "albumName": "Album Name",
      "albumArt": "https://i.scdn.co/image/...",
      "duration": 180000,
      "previewUrl": "https://p.scdn.co/mp3-preview/...",
      "spotifyUrl": "https://open.spotify.com/track/abc123",
      "isLocal": true
    }
  ],
  "artistCount": 25,
  "location": {
    "city": "Boston",
    "country": "United States"
  },
  "radius": 100
}
```

**Error Responses:**
- `400 Bad Request`: Invalid parameters (missing lat/lng, radius out of range)
- `500 Internal Server Error`: Database or external API failure

**Business Logic:**
1. Validate input parameters
2. Check queue cache (Redis) for recent identical query
3. If cached, return immediately
4. Query database for artists in radius
5. If <10 artists, expand radius (2x) and retry
6. For each artist, fetch top 3-5 tracks from Spotify
7. Shuffle artists for variety
8. Compile first 50 tracks
9. Reverse geocode coordinates to city name
10. Cache result for 1 hour
11. Return response

---

### GET `/artists?lat={lat}&lng={lng}&radius={radius}`

**Purpose:** Get list of artists in radius (for debugging/admin)

**Query Parameters:**
- `lat` (required): Latitude
- `lng` (required): Longitude
- `radius` (required): Radius in km

**Response (200 OK):**
```json
{
  "artists": [
    {
      "id": 1,
      "name": "Local Band",
      "spotifyId": "xyz789",
      "locationCity": "Boston",
      "distance": 5.2
    }
  ],
  "count": 25
}
```

---

### POST `/playlist/create` (Phase 5)

**Purpose:** Create Spotify playlist from track list

**Request Body:**
```json
{
  "name": "LocalBeats - Boston",
  "trackUris": ["spotify:track:abc", "spotify:track:def"],
  "accessToken": "user_spotify_access_token"
}
```

**Response (200 OK):**
```json
{
  "playlistId": "playlist123",
  "playlistUrl": "https://open.spotify.com/playlist/playlist123",
  "trackCount": 15
}
```

**Business Logic:**
1. Validate access token with Spotify
2. Get user's Spotify user ID
3. Create empty playlist
4. Add tracks in batches (max 100 per request)
5. Return playlist URL

---

## MOBILE APP STATE MANAGEMENT

### Redux Store Structure

**Auth Slice:**
```
{
  tokens: {
    accessToken: string,
    refreshToken: string,
    expiresAt: number
  },
  isAuthenticated: boolean,
  isLoading: boolean,
  error: string | null
}
```

**Queue Slice:**
```
{
  tracks: Track[],
  currentIndex: number,
  artistCount: number,
  location: { city: string, country: string },
  radius: number,
  isLoading: boolean,
  error: string | null
}
```

**Playback Slice:**
```
{
  isPlaying: boolean,
  progress: number,
  duration: number,
  currentTrack: Track | null,
  isPolling: boolean
}
```

**Location Slice:**
```
{
  currentLocation: { latitude: number, longitude: number },
  selectedLocation: { latitude: number, longitude: number },
  hasPermission: boolean,
  isLoading: boolean
}
```

**Starred Tracks:**
```
{
  starredTrackIds: string[],
  sessions: Array<{
    date: string,
    location: string,
    tracks: string[]
  }>
}
```

---

## USER FLOWS

### Flow 1: First-Time User

1. User opens app
2. Splash screen with app logo (2 seconds)
3. Location permission prompt → User grants
4. Spotify login prompt → User taps "Login with Spotify"
5. Redirects to Spotify authorization page
6. User grants permissions
7. Returns to app, shows globe view
8. Globe animates zoom to user's location (smooth 2-second animation)
9. Radius circle appears (100km)
10. Auto-generate queue starts (loading indicator)
11. Queue appears with 50 songs
12. User taps play
13. Music starts playing immediately
14. User sees playback controls and progress

**Total time: ~30 seconds from launch to music playing**

---

### Flow 2: Exploring New Location

1. User drags globe to Tokyo
2. "Search this area" button appears
3. User taps button
4. Loading indicator: "Finding Tokyo artists..."
5. New queue generates (3-5 seconds)
6. Queue refreshes with 50 new tracks
7. User taps play
8. Music switches to new queue
9. User stars a few tracks
10. Continues exploring (Paris, Rio, etc.)

---

### Flow 3: Starring and Saving Playlist

1. User playing music from Boston queue
2. Likes a song, taps star icon
3. Star fills, track added to starred list
4. User stars 10 more tracks throughout session
5. User taps "Starred Tracks" tab
6. Sees all 11 starred tracks
7. Taps "Save to Spotify"
8. Dialog prompts for name
9. User enters "Best of Boston"
10. Playlist creates on Spotify
11. Success message with "Open in Spotify" button
12. User taps, opens Spotify app with new playlist

---

## TECHNICAL CHALLENGES & SOLUTIONS

### Challenge 1: MusicBrainz Doesn't Support Direct Radius Search

**Problem:** MusicBrainz API searches by area name (city), not coordinates + radius.

**Solution:**
1. Import MusicBrainz database dump to PostgreSQL (recommended for production)
2. Add PostGIS extension for geospatial queries
3. Geocode all city names to coordinates
4. Run PostGIS radius queries locally
5. Update database weekly with new MusicBrainz data

**Alternative (Simpler MVP):**
1. When user searches location, reverse geocode to city name
2. Query MusicBrainz API for that city
3. Store results in your database with coordinates
4. Build up database organically as users explore
5. Run background jobs to pre-populate popular cities

---

### Challenge 2: Matching MusicBrainz Artists to Spotify

**Problem:** Artist names may not match exactly between databases.

**Solution:**
1. First, check if MusicBrainz artist record has Spotify URL in relationships → Extract Spotify ID (most reliable)
2. If no URL, search Spotify API for artist name: `GET /search?q=artist:{name}`
3. Take top result if name similarity is high (use fuzzy matching library)
4. Store mapping in database to avoid repeated searches
5. Accept ~80-90% match rate (some artists won't be on Spotify)

**Fuzzy Matching Logic:**
- Normalize names: lowercase, remove "the", remove punctuation
- Calculate Levenshtein distance
- Accept match if similarity > 85%

---

### Challenge 3: Spotify Playback Polling Overhead

**Problem:** Polling Spotify API every 3 seconds for current state = high API usage.

**Solution:**
1. Use predictive timing: Calculate when track will end based on duration
2. Poll infrequently (every 10 seconds) during middle of track
3. Poll frequently (every 2 seconds) when near end (last 10 seconds)
4. Stop polling when user pauses
5. Use Spotify's `progress_ms` to update UI smoothly between polls

**Optimization:**
```
Track starts at 0ms, duration 180000ms (3 minutes)
- First 2:30: Poll every 10 seconds, extrapolate progress
- Last 30 seconds: Poll every 2 seconds
- When progress >= duration - 1000ms: Trigger next track
```

---

### Challenge 4: Not Enough Artists in Rural Areas

**Problem:** Small towns may have <5 artists, can't fill 50-song queue.

**Solution:**
1. If query returns <10 artists, automatically double radius
2. Retry until ≥10 artists or max radius (500km)
3. Display message: "Expanded search to 250km to find more artists"
4. As last resort, use Spotify's "Related Artists" feature:
   - Get the few local artists found
   - Get their related artists
   - Label as "Similar to [Local Artist Name]"
5. This ensures queue always has 50 tracks

---

### Challenge 5: Spotify Premium Requirement

**Problem:** Full playback requires Spotify Premium subscription.

**Solution:**
1. Detect account type via API: Check for 403 errors on playback
2. If free user, switch to "Preview Mode":
   - Play 30-second preview clips (available in track metadata)
   - Show banner: "Upgrade to Spotify Premium for full tracks"
   - Preview clips don't require authentication
3. Optionally, provide alternative playback via YouTube links (future)

---

### Challenge 6: Token Expiration During Playback

**Problem:** Access token expires after 1 hour, may happen mid-session.

**Solution:**
1. Before every Spotify API call, check if token expires in <5 minutes
2. If expiring soon, proactively refresh token
3. If API call returns 401, immediately refresh and retry
4. Store new token automatically
5. Continue playback seamlessly without user intervention

**Retry Logic:**
```
function callSpotifyAPI(endpoint, data) {
  1. Check if token expires soon → Refresh if needed
  2. Make API call
  3. If 401 error → Refresh token → Retry once
  4. If still fails → Log out user
  5. Return result
}
```

---

## DEVELOPMENT PHASES

### Phase 0: Setup & Prerequisites (Week 1)
**Goal:** Development environment ready

**Tasks:**
1. Create project directories (mobile-app, backend, shared)
2. Initialize React Native app with Expo
3. Initialize Node.js backend with Express
4. Set up Docker Compose for PostgreSQL + Redis
5. Create database schema with PostGIS
6. Register Spotify Developer app, get credentials
7. Set up environment variables
8. Initialize Git repository

**Deliverables:**
- Empty projects scaffolded
- Databases running locally
- Spotify app registered
- Can run `npm start` for both mobile and backend

---

### Phase 1: Backend Foundation & Data (Weeks 2-3)
**Goal:** Backend can fetch artists and generate queues

**Tasks:**
1. Create database connection and models
2. Implement MusicBrainz API client
3. Implement Nominatim geocoding service
4. Implement Spotify API client (server-to-server)
5. Build artist matching logic (MusicBrainz → Spotify)
6. Populate database with artists from major cities
7. Create queue generation algorithm
8. Build API endpoint: `POST /queue/generate`
9. Test with various locations

**Deliverables:**
- Database has 10,000+ artists with coordinates
- Backend API returns 50-track queues
- Queue generation takes <5 seconds
- Can test via Postman/curl

---

### Phase 2: Mobile App - Auth & Basic UI (Weeks 3-4)
**Goal:** User can log in with Spotify, see basic UI

**Tasks:**
1. Set up React Navigation
2. Create screen structure (Globe, Queue, Starred, Auth)
3. Implement Spotify OAuth flow (PKCE)
4. Build auth state management (Redux)
5. Implement token storage (AsyncStorage)
6. Implement token refresh logic
7. Create backend API client wrapper
8. Test full auth flow

**Deliverables:**
- User can log in with Spotify
- Tokens stored and refreshed automatically
- App has basic navigation

---

### Phase 3: Globe Interface & Location (Weeks 5-6)
**Goal:** Interactive globe with location detection

**Tasks:**
1. Integrate Mapbox GL or React Native Maps
2. Implement 3D globe view
3. Request location permissions
4. Implement GPS location detection
5. Display user location on globe
6. Implement pan/zoom gestures
7. Add radius circle visualization
8. Add "Search this area" button
9. Connect globe to queue generation API
10. Display loading states

**Deliverables:**
- Beautiful interactive globe
- Auto-zoom to user location
- Can pan to any location and generate queue

---

### Phase 4: Spotify Playback (Weeks 7-8)
**Goal:** Play music in background, auto-advance queue

**Tasks:**
1. Implement playback controls UI
2. Create playback state management (Redux)
3. Implement Spotify playback API wrapper
4. Build polling loop for current playback state
5. Implement auto-advance logic
6. Add play/pause/skip buttons
7. Display progress bar
8. Highlight current track in queue
9. Handle errors (not Premium, track unavailable)
10. Implement fallback to 30-second previews

**Deliverables:**
- Music plays in background via Spotify
- Auto-advances through 50-track queue
- Playback controls work smoothly
- No app switching required

---

### Phase 5: Star Tracks & Playlists (Week 9)
**Goal:** Save favorite tracks to Spotify playlists

**Tasks:**
1. Add star button to track items
2. Implement starred tracks storage (AsyncStorage)
3. Create "Starred Tracks" screen
4. Build playlist name input dialog
5. Implement Spotify playlist creation API calls
6. Add "Save to Spotify" button
7. Display success/error messages
8. Add deep link to open playlist in Spotify

**Deliverables:**
- User can star tracks
- Can view all starred tracks
- Can save as Spotify playlist
- Playlist appears in user's Spotify account

---

### Phase 6: Polish & Testing (Week 10)
**Goal:** Production-ready MVP

**Tasks:**
1. UI/UX polish (animations, transitions)
2. Add loading states for all async operations
3. Improve error messages
4. Add empty states ("No tracks starred yet")
5. Test on physical devices (iOS & Android)
6. Test edge cases (no internet, GPS off, Spotify offline)
7. Performance optimization (reduce re-renders)
8. Add app icon and splash screen
9. Fix bugs
10. Write README documentation

**Deliverables:**
- Stable, polished app
- Works on iOS and Android
- Handles errors gracefully
- Ready for beta testing

---

### Phase 7: Bandcamp Integration (Future - Weeks 11-12)
**Goal:** Add indie/local artists from Bandcamp

**Tasks:**
1. Build Bandcamp web scraper (Python)
2. Scrape location-tagged artists
3. Store in `bandcamp_artists` table
4. Update queue generator to include Bandcamp artists
5. Add Bandcamp player fallback for non-Spotify tracks
6. Schedule scraper to run weekly

**Deliverables:**
- 50,000+ additional indie artists
- Better coverage for small cities
- More diverse music selection

---

## MVP DEFINITION

**What's IN Scope for MVP:**
✅ 3D globe interface with pan/zoom
✅ Auto-detect user location
✅ Generate 50-song queue from location (100km radius)
✅ MusicBrainz as primary data source
✅ Spotify background playback with auto-advance
✅ Play/pause/skip controls with progress bar
✅ Star tracks
✅ Save starred tracks as Spotify playlist
✅ Explore different locations by panning globe
✅ Works on iOS and Android

**What's OUT of Scope (Future Phases):**
❌ Bandcamp/SoundCloud integration
❌ Genre filters
❌ Decade/era filters
❌ Multiple radius options (fixed at 100km for MVP)
❌ Artist profile pages
❌ Social features (sharing, following users)
❌ Offline mode
❌ Playback history
❌ User preferences/settings
❌ Onboarding tutorial
❌ Analytics/tracking

---

## SUCCESS METRICS

**MVP is successful if:**

1. ✅ User can open app and see their location on globe
2. ✅ User can generate queue with ≥20 songs (minimum) for any location
3. ✅ Music plays in background without app switching
4. ✅ Queue auto-advances through tracks
5. ✅ User can star tracks and save to Spotify
6. ✅ User can explore 10+ different locations
7. ✅ 90% of API calls succeed
8. ✅ App doesn't crash during normal use
9. ✅ Queue generation completes in <5 seconds
10. ✅ Playback controls respond in <1 second

**Performance Targets:**
- Queue generation: <5 seconds
- Globe rendering: 60fps
- App launch to music playing: <30 seconds (including auth)
- Spotify API polling: every 3-5 seconds
- Battery impact: <10% per hour of playback
- Database query: <500ms for radius search

---

## FINAL NOTES FOR LLM IMPLEMENTATION

### Key Principles:
1. **User stays in app** - No app switching during playback
2. **Spotify is background service** - Music streams through Spotify, but user controls everything from your app
3. **Local-first discovery** - Every track comes from an artist with geographic ties to the search area
4. **Exploration-focused** - Globe interface makes discovering new music intuitive and fun
5. **Playlist as artifact** - Starred tracks become curated playlists user can keep

### Critical Implementation Details:
- **Use Option B for playback** (polling method, NOT Web Playback SDK)
- **PostGIS is essential** for fast radius queries (standard SQL won't scale)
- **Token management is critical** - Handle refresh automatically and transparently
- **Error handling is UX** - Network errors, API limits, missing data should never crash app
- **Cache aggressively** - Queue generation is expensive, cache for 1 hour

### What to Build First:
1. Backend API with queue generation (test via Postman first)
2. Mobile auth flow (must work before anything else)
3. Simple list-based queue UI (test playback before building globe)
4. Globe interface (most complex UI piece)
5. Star/playlist features (easiest, build last)

### Testing Strategy:
- Test with real device (Expo Go app)
- Use multiple locations: major city, small town, rural area
- Test with Premium and Free Spotify accounts
- Test network failures (airplane mode, slow 3G)
- Test token expiration (set token to expire in 1 minute)

---

## ESTIMATED EFFORT

**Total Time:** 10-12 weeks for full-featured MVP

**By Phase:**
- Phase 0 (Setup): 1 week
- Phase 1 (Backend): 2 weeks
- Phase 2 (Auth): 1 week
- Phase 3 (Globe): 2 weeks
- Phase 4 (Playback): 2 weeks
- Phase 5 (Playlists): 1 week
- Phase 6 (Polish): 1 week
- Phase 7 (Bandcamp): 2 weeks (optional)

**Complexity Breakdown:**
- 🟢 Easy: Auth flow, API endpoints, star tracks
- 🟡 Medium: Queue generation, database setup, UI components
- 🔴 Hard: Globe interface, Spotify playback polling, artist matching

---

## PROMPT FOR LLM CODER

**Use this prompt when instructing an AI coding agent:**

```
Build a mobile music discovery app with the following requirements:

PROJECT: Location-based music discovery app with 3D globe interface

TECH STACK:
- Frontend: React Native (Expo) with TypeScript
- Backend: Node.js + Express + TypeScript
- Database: PostgreSQL with PostGIS
- External APIs: Spotify, MusicBrainz, Nominatim

CORE FEATURES:
1. Interactive 3D globe interface with user location detection
2. Generate 50-song queues of local artists based on geographic radius
3. Control Spotify playback in background via API polling (Option B)
4. Star favorite tracks and save as Spotify playlists
5. Explore any location on Earth by panning/zooming globe

KEY REQUIREMENTS:
- User must stay in app during playback (no app switching)
- Music plays through Spotify in background
- Auto-advance through queue when tracks end
- Use PostGIS for fast geospatial radius queries
- Poll Spotify API every 3-5 seconds for playback state
- Handle token refresh automatically
- Fallback to 30-second previews for free users

IMPLEMENTATION ORDER:
1. Phase 0: Setup (project structure, Docker, Spotify registration)
2. Phase 1: Backend (MusicBrainz integration, queue generation)
3. Phase 2: Mobile auth (Spotify OAuth with PKCE)
4. Phase 3: Globe interface (Mapbox/Maps, location detection)
5. Phase 4: Playback (Spotify API polling, auto-advance)
6. Phase 5: Playlists (star tracks, create Spotify playlists)
7. Phase 6: Polish (error handling, loading states, testing)

Refer to the full specification document for detailed API endpoints, database schema, user flows, and technical solutions to common challenges.

Build the MVP (Phases 0-6) first. Start with Phase 0.
```

---

END OF SPECIFICATION DOCUMENT
