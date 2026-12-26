# WiFi Web Radio Receiver

* Web Radio URL stream station with memory to 10 positions.
* Controls stations and settings on the web server.
* Include Audio Codecs for MP3, AAC, FLAC, WAV, Opus, Vorbis and M4A.
* Include Over-The-Air (OTA) firmware update support via private GitHub Releases.

# Firmware Version History:

* V1.00 - Native Software.
* V1.01 - Added an infrared remote control transmitter to control the Denon AVR-2310.
* V2.00 - New functions:
   - Remodeled code structure.
   - Added Web-Server for WiFi configuration and url's edition.
* V2.01 - Various bugs fixed. 
* V2.02 - Fixed the HTML page where the text boxes were misaligned.
* V2.03 - New functions:
   - Added MDNS Control (Alias ip: http://webradio.local).
   - Added fix IP in host network (WebRadio_Config, 192.168.4.1).
   - Added MUTE function (DAC is muted during startup and stop mode). 
* V2.04 - New functions:
   - Updated HTML router (Separated the player from the settings).
   - Added status led (vide note).
* V2.05 - Various bugs fixed.
* V2.06 - Updated OLED display exhibition.
* V2.07 - 
   - Updated IR-RX remote control routine.
   - Removed IR-TX Denon controller and NVIX remote control.
* V2.08 - Updated OLED display exhibition.
* V2.09 - Various bugs fixed:
   - Fixed INFO remote key toggle to restore the previous screen on second press.
   - Fixed OLED top bar text truncation when displaying MUTE status.
   - Fixed OLED scroll width calculation using exact pixel bounds for UTF-8 characters.
   - Fixed DAC mute state sync when changing stations or adjusting volume.
   - Fixed invalid CSS property (margin-x) in the settings confirmation HTML page.
   - Removed duplicate mDNS initialization.
* V2.10 - New functions:
   - Added Stand-by power-saving mode (mutes DAC, turns off OLED/LED, reduces CPU clock and enables Wi-Fi modem sleep).
   - Added IR remote POWER key and GPIO button (with debounce) to toggle Stand-by mode.
   - Added centered "STAND-BY" and "POWER ON" status messages on the OLED display during power transitions.
* V2.11 - Various bugs fixed and audio improvements:
   - Fixed status LED freezing during WiFi reconnection.
   - Fixed audio stream and DAC mute state when WiFi connection drops unexpectedly.
   - Fixed IR remote Play/Stop and station selection commands triggering when WiFi is disconnected.
   - Fixed OLED scroll lag and text alignment when waking up from Stand-by mode.
   - Improved mDNS reliability on Windows and Android by disabling WiFi modem sleep and setting DHCP hostname.
   - Improved the dynamic range of the volume bar (level 15 to 25.).
* V2.12 - New functions and fix:
   - Added Over-The-Air (OTA) firmware update support via private GitHub Releases.
   - Fixed the boot loop and the heap/SSL conflict that occurred because the OTA check was being executed after the audio stream had started.
   - Fixed GitHub REST API endpoint URL and JSON assets array parsing to detect new firmware versions.
   - Implemented two-step HTTP redirect handling (302) to download private release binaries from AWS S3 without token header conflicts.
   - Added a real-time percentage progress bar on the OLED display during OTA firmware updates.
* V2.13 - New functions and fix:
   - Fixed infinite OTA update loop by replacing float comparison with Semantic Versioning (SemVer) string parsing.
   - Isolated WiFiClientSecure instances across GitHub API, 302 redirect, and AWS S3 download steps to prevent TLS buffer conflicts.
   - Optimized internal SRAM usage during OTA and WebServer rendering using scoped JSON parsing and String buffer pre-allocation (reserve).
   - Added PSRAM and free SRAM diagnostics during boot in setup().
* V2.14 - Security improvements:
   - Added HTTP Basic Authentication to protect the settings (/config) and save (/save) web routes.
   - Added sanitization to prevent Cross-Site Scripting (XSS) and HTML layout breaks from special characters.
   - Masked the stored Wi-Fi password in the web interface so it is never exposed in the HTML source code.
* V2.15 - Improvements to the OLED display routine:
   - Fixed OLED display retaining the previous station name when loading an offline or invalid stream.
   - Cleared previous metadata immediately upon station change, displaying "Connecting..." until stream response.
   - Displayed "Offline Station" and muted the DAC on connection failures, HTTP errors, stream EOF, or 8-second connection timeout.
* V2.16 - Stability & SRAM Optimization:
   - Synchronized 'isMuted' and 'isPlaying_flag' states on stream errors, EOF, and connection timeouts;
   - Replaced 'strncpy' with safe 'snprintf' to guarantee null-termination in title buffers;
   - Auto-wakes system from Stand-by (80 MHz) when a station is triggered via Web UI;
   - Increased OLED_SCROLL_INTERVAL from 35ms to 50ms to reduce I2C bus blocking time during audio playback;
   - Implemented HTTP Chunked Transfer ('sendContent') in handleRoot() and handleConfig() (<512B peak SRAM);
   - Refactored escapeHTML() into a single-pass loop with pre-allocated capacity to eliminate Heap fragmentation;
* V2.17 - Bug fixes and connection stability improvements:
   - Fixed isPlaying flag remaining true when audio.connecttohost() fails.
   - Prevented DAC unmuting on IR volume/mute commands when no stream is playing.
   - Isolated SoftAP mode (WIFI_AP) and skipped background Wi-Fi scans in reconnectWiFi() during configuration.
   - Displayed saved station name from memory on evt_bitrate when stream lacks ICY name metadata.
   - Improved SemVer parser in isNewerVersion() to skip non-numeric prefixes in GitHub release tags.
   - Stopped playback and muted DAC when selecting an empty station slot.
   - Added Task Watchdog Timer reset during OTA firmware download progress.
   - Eliminated initial AAC stream audio dropouts by prioritizing audio.loop() socket draining and deferring OLED I2C updates during the first 2 seconds of stream buffering.

* V2.18 - Bug fixes and stability improvements:
   - Fixed WiFi reconnection: the stream now resumes only if the radio was playing (or connecting) when the connection dropped.
   - Fixed permanent SoftAP lock-up when the router is not ready at boot: with a saved SSID and no client on the AP, the radio restarts after 60 s to retry.
   - Stream connection timeout now starts after connecttohost() returns (it blocks for up to 8 s).
   - "Connecting..." frame is drawn on the OLED before the blocking connection starts.
   - Fixed UP/DOWN station navigation getting stuck on an empty station slot.
   - Fixed savedStreamTitle staying on "Connecting..." when INFO is toggled during the connection.
   - Web server is now serviced in Stand-by, so a station started from the Web UI wakes the radio (V2.16 feature).
   - Station index is validated before waking up from Stand-by.
   - Pending stream reconnection is cancelled when entering Stand-by (avoids a double connection on wake-up).
   - Web pages: station rows are sent in small pieces instead of fixed-size snprintf buffers (no truncated HTML on long names/URLs).
   - /control now answers the browser (303) before the blocking station change.
   - DAC mute pin is configured at the very beginning of setup() (DAC muted during the whole boot).
   - A missing OLED no longer halts the radio: it runs headless.
   - "AP MODE" / 192.168.4.1 are shown only when the SoftAP is really active (otherwise "NO WIFI" / reconnecting message).
   - IR VOL+/VOL- now also unmute when the volume is already at its limit.
   - Stop commands (IR OK / Web) clear isPlaying before stopSong().
   - Update.abort() on failed OTA write; getSystemInfo() MAC is zero-padded (%012llX).
  
  * V2.19 - Cleanup, debug macros and robustness (private OTA and fixed passwords kept):
   - All Serial debug output now goes through DBG(). With DEBUG_SERIAL = 0 every debug print, Serial.begin() and the debug-only boot delays are removed.
   - getSystemInfo() is compiled only when DEBUG_SERIAL = 1.
   - Removed unused code: errorHandler()/debug_errorCode, oledStationName (it was never displayed) and SPDIF_TX_PIN.
   - Physical POWER button code is kept, but compiled only when HAS_POWER_BUTTON = 1.
   - Passwords stay fixed in the code: WEB_ADMIN_PASS (web) and AP_PASSWORD (SoftAP). The SoftAP name gets the last MAC bytes (AP_SSID_ADD_MAC).
   - OTA unchanged: private GitHub release read with the token (GITHUB_API_LATEST / GITHUB_TOKEN).
   - Last station and volume are restored at boot (saved to flash 30 s after the last change).
   - Web: CSRF token on /save and /factory, login lockout after 5 failures, input validation (lengths, http/https URLs, UTF-8 safe truncation), "open Wi-Fi" checkbox.
   - Factory reset: hold FACTORY_RESET_PIN (BOOT button, 6 s) or use the web button.
   - Stream stall watchdog: reconnects (3 attempts) when the audio input buffer stays empty; then reports the station as offline. The buffer level is read through AudioCompat.h.
   - setOfflineState() replaces four duplicated "offline" blocks.
 
# Hardware Revision History:

* REV.A - Native Hardware.
* REV.B
  - Fixed spacing of the rear connectors.
  - Fixed OLED display pinout.
  - Remodeled pannel layout.
