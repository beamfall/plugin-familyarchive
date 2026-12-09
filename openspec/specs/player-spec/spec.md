# player-spec Specification

## Purpose

The Player Specs this plugin declares, which tell core and the clients how the player presents its Media (ADR-0246).

## Requirements

### Requirement: The bundle declares its Player Spec

This plugin SHALL declare a Player Spec (`recording`) with `schemaVersion` 1 and an explicit `requiredCapabilities`: the `video` host preset with stage `auto`, so a recording with a picture plays on the video stage and an audio-only recording gets the audio stage. The specs SHALL pass the plugin-sdk validator with no diagnostics.

#### Scenario: Play an audio-only recording

- **WHEN** a client plays an archive recording with no video track
- **THEN** the player shows the audio stage
