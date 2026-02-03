# Test Coverage Analysis

## Executive Summary

This codebase currently has **zero test coverage**. There are no test files (`*_test.go`), no testing infrastructure, and the CI/CD pipeline only validates that the code compiles—not that it functions correctly. This analysis identifies priority areas where tests should be added.

---

## Current State

| Metric | Value |
|--------|-------|
| Total Go files | ~23 |
| Total lines of code | ~12,300+ |
| Test files | 0 |
| Test coverage | 0% |
| CI test step | None |

---

## Priority 1: Critical - Pure Functions (Easy Wins)

These functions have no external dependencies and are ideal candidates for unit testing. They're easy to test and provide immediate value.

### 1.1 URL Parsing Functions (`main.go:98-158`)

**Functions to test:**
- `checkUrl(url string) (string, string)`
- `checkUrlMv(url string) (string, string)`
- `checkUrlSong(url string) (string, string)`
- `checkUrlPlaylist(url string) (string, string)`
- `checkUrlStation(url string) (string, string)`
- `checkUrlArtist(url string) (string, string)`

**Why important:** These functions parse user input and extract storefront/ID. Incorrect parsing causes download failures.

**Test cases to cover:**
- Valid album URLs (music.apple.com, beta.music.apple.com, classical.music.apple.com)
- Valid song/playlist/artist/station URLs
- URLs with query parameters (`?i=123456`)
- Invalid/malformed URLs
- Edge cases: empty strings, partial URLs, wrong domains

**Example test file:** `main_test.go`
```go
func TestCheckUrl(t *testing.T) {
    tests := []struct {
        name        string
        url         string
        wantCountry string
        wantID      string
    }{
        {"valid album", "https://music.apple.com/us/album/1440857781", "us", "1440857781"},
        {"beta domain", "https://beta.music.apple.com/gb/album/xyz/123456", "gb", "123456"},
        {"with query params", "https://music.apple.com/us/album/test/123?i=456", "us", "123"},
        {"invalid url", "https://spotify.com/album/123", "", ""},
        {"empty string", "", "", ""},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            country, id := checkUrl(tt.url)
            if country != tt.wantCountry || id != tt.wantID {
                t.Errorf("checkUrl(%q) = (%q, %q), want (%q, %q)",
                    tt.url, country, id, tt.wantCountry, tt.wantID)
            }
        })
    }
}
```

### 1.2 String Utility Functions (`main.go:72-86, 420-427`)

**Functions to test:**
- `LimitString(s string) string`
- `isInArray(arr []int, target int) bool`
- `contains(slice []string, item string) bool`

**Test cases:**
- String limiting with various lengths
- Array/slice membership checks
- Empty inputs

### 1.3 CJK Detection (`utils/lyrics/lyrics.go:81-122`)

**Function:** `containsCJK(s string) bool`

**Why important:** Determines whether to use transliteration for lyrics. Wrong detection = wrong lyrics output.

**Test cases:**
- Pure ASCII text → false
- Japanese hiragana/katakana → true
- Chinese characters → true
- Korean hangul → true
- Mixed CJK and ASCII → true
- Extended Unicode ranges (CJK Extension B, etc.)
- Empty string

---

## Priority 2: High - Data Transformation Logic

### 2.1 TTML to LRC Conversion (`utils/lyrics/lyrics.go:124-252, 254-413`)

**Functions to test:**
- `TtmlToLrc(ttml string) (string, error)`
- `conventSyllableTTMLToLRC(ttml string) (string, error)` (note: typo in original)

**Why important:** Complex XML parsing and timestamp conversion. Bugs here cause corrupt lyrics files.

**Test approach:** Create sample TTML fixtures and verify LRC output.

**Test cases:**
- Line-by-line synced lyrics
- Word-by-word (syllable) synced lyrics
- Lyrics with translations
- Lyrics with transliterations
- Various timestamp formats (`HH:MM:SS.ms`, `MM:SS.ms`, `SS.ms`)
- Unsynced lyrics (`itunes:timing="None"`)
- Malformed TTML → proper error handling
- Empty/missing elements

**Example test file:** `utils/lyrics/lyrics_test.go`
```go
func TestTtmlToLrc(t *testing.T) {
    ttmlInput := `<?xml version="1.0"?>
    <tt xmlns:itunes="..." itunes:timing="Line">
      <body><div>
        <p begin="00:15.500">Hello world</p>
        <p begin="00:18.200">Second line</p>
      </div></body>
    </tt>`

    want := "[00:15.50]Hello world\n[00:18.20]Second line"
    got, err := TtmlToLrc(ttmlInput)
    if err != nil {
        t.Fatalf("TtmlToLrc() error = %v", err)
    }
    if got != want {
        t.Errorf("TtmlToLrc() = %q, want %q", got, want)
    }
}
```

### 2.2 Timestamp Parsing (within lyrics.go)

The `parseTime` inner function handles multiple timestamp formats. Extract and test independently:
- `"1:23:45.678"` → hours, minutes, seconds, milliseconds
- `"23:45.678"` → minutes, seconds, milliseconds
- `"45.678"` → seconds, milliseconds

---

## Priority 3: High - Cryptographic/DRM Logic

### 3.1 CDM (Content Decryption Module) (`utils/runv3/cdm/cdm.go`)

**Functions to test:**
- `NewCDM(privateKey string, clientID []byte, initData []byte) (CDM, error)`
- `SetServiceCertificate(certData []byte) error`
- `GetLicenseRequest() ([]byte, error)`
- `GetLicenseKeys(licenseRequest []byte, licenseResponse []byte) ([]Key, error)`

**Why important:** Core functionality. Failures here = no downloads work.

**Test approach:**
1. Unit test with mock keys/certificates
2. Test error handling for invalid inputs
3. Test session ID generation format
4. Test padding/unpadding functions

**Test cases:**
- Valid private key parsing
- Invalid/malformed private key → error
- initData too short (<32 bytes) → error
- Session ID format verification (16 hex chars + "01" + zeros)
- License request protobuf structure validation
- Key decryption with known test vectors

**Example test file:** `utils/runv3/cdm/cdm_test.go`
```go
func TestNewCDM_InvalidPrivateKey(t *testing.T) {
    _, err := NewCDM("not a valid key", []byte{}, make([]byte, 64))
    if err == nil {
        t.Error("NewCDM() expected error for invalid private key")
    }
}

func TestNewCDM_InitDataTooShort(t *testing.T) {
    validKey := "-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----"
    _, err := NewCDM(validKey, []byte{}, make([]byte, 16))
    if err == nil || err.Error() != "initData not long enough" {
        t.Errorf("NewCDM() expected 'initData not long enough' error, got %v", err)
    }
}
```

---

## Priority 4: Medium - Configuration & File Operations

### 4.1 Configuration Loading (`main.go:57-70`)

**Function:** `loadConfig() error`

**Test approach:** Use temp files with various config scenarios.

**Test cases:**
- Valid config file
- Missing config file
- Invalid YAML syntax
- Missing required fields
- Invalid storefront (not 2 chars) → defaults to "us"
- Type mismatches in config values

### 4.2 File Existence Check (`main.go:88-96`)

**Function:** `fileExists(path string) (bool, error)`

**Test cases:**
- Existing file → (true, nil)
- Non-existing path → (false, nil)
- Directory (not file) → (false, nil)
- Permission denied scenarios

### 4.3 Forbidden Filename Sanitization

**Variable:** `forbiddenNames = regexp.MustCompile(`[/\\<>:"|?*]`)`

Test that filenames are properly sanitized across platforms.

---

## Priority 5: Medium - API Response Parsing

### 5.1 JSON Response Structures (`utils/structs/structs.go`, `utils/ampapi/*.go`)

**Test approach:** Create sample API response fixtures and verify parsing.

**What to test:**
- Album response parsing
- Song response parsing
- Artist response parsing
- Playlist response parsing
- Handling of missing optional fields
- Handling of unexpected extra fields

**Example test file:** `utils/ampapi/album_test.go`
```go
func TestParseAlbumResponse(t *testing.T) {
    jsonData := `{"data":[{"id":"123","attributes":{"name":"Test Album"}}]}`
    // Parse and verify structure
}
```

---

## Priority 6: Lower - Integration Tests (Requires Mocking)

### 6.1 Token Retrieval (`utils/ampapi/token.go`)

**Function:** `GetToken() (string, error)`

**Test approach:** Mock HTTP responses or use httptest.

**Test cases:**
- Successful token extraction
- Network failure handling
- Changed website structure (regex doesn't match)
- Empty response body

### 6.2 Lyrics Fetching (`utils/lyrics/lyrics.go:30-78`)

**Function:** `Get(storefront, songId, lrcType, language, lrcFormat, token, mediaUserToken string) (string, error)`

**Test cases:**
- MediaUserToken validation (<50 chars → error)
- Successful lyrics fetch with TTML format
- Successful lyrics fetch with LRC conversion
- Song without lyrics
- Invalid token/auth errors

### 6.3 Certificate Data Fetching (`utils/runv3/cdm/pssh.go`)

**Function:** `GetCertData(client *http.Client, licenseURL string) ([]byte, error)`

**Test approach:** Use httptest to mock the license server.

---

## Recommended Testing Infrastructure

### 1. Add Testing Dependencies

Update `go.mod`:
```
require (
    github.com/stretchr/testify v1.8.4  // Already indirect, make direct
)
```

### 2. Create Test Fixtures Directory

```
testdata/
├── lyrics/
│   ├── sample_line_ttml.xml
│   ├── sample_syllable_ttml.xml
│   └── expected_output.lrc
├── config/
│   ├── valid_config.yaml
│   └── invalid_config.yaml
└── api_responses/
    ├── album_response.json
    └── song_response.json
```

### 3. Update CI/CD Pipeline

Add to `.github/workflows/go.yml`:
```yaml
- name: Run tests
  run: go test -v -race -coverprofile=coverage.out ./...

- name: Upload coverage
  uses: codecov/codecov-action@v3
  with:
    files: ./coverage.out
```

### 4. Add Makefile Targets

```makefile
test:
    go test -v ./...

test-coverage:
    go test -coverprofile=coverage.out ./...
    go tool cover -html=coverage.out -o coverage.html

test-race:
    go test -race ./...
```

---

## Implementation Roadmap

### Phase 1: Quick Wins (1-2 days)
- [ ] Add tests for URL parsing functions
- [ ] Add tests for utility functions (LimitString, contains, isInArray)
- [ ] Add tests for containsCJK function
- [ ] Set up CI test step

### Phase 2: Core Logic (3-5 days)
- [ ] Add tests for TTML→LRC conversion
- [ ] Add tests for CDM initialization
- [ ] Add tests for config loading
- [ ] Add tests for file operations

### Phase 3: Integration (5-7 days)
- [ ] Add httptest mocks for API calls
- [ ] Add tests for token retrieval
- [ ] Add tests for lyrics fetching
- [ ] Add tests for license key operations

### Phase 4: Comprehensive Coverage (Ongoing)
- [ ] Add edge case tests discovered during development
- [ ] Add regression tests for reported bugs
- [ ] Target 70%+ code coverage

---

## Estimated Impact

| Area | Risk Without Tests | Effort to Test |
|------|-------------------|----------------|
| URL Parsing | High (user input) | Low |
| TTML→LRC | High (data corruption) | Medium |
| CDM/DRM | Critical (core feature) | Medium-High |
| Config Loading | Medium | Low |
| API Parsing | Medium | Medium |
| HTTP Operations | Medium | High (needs mocking) |

---

## Conclusion

The lack of testing infrastructure represents a significant technical debt. Starting with Priority 1 (pure functions) provides immediate value with minimal effort. The CDM testing (Priority 3) is critical for the core functionality but requires more sophisticated test setup.

Recommended starting point: Create `main_test.go` with URL parsing tests and `utils/lyrics/lyrics_test.go` with CJK detection and simple TTML conversion tests.
