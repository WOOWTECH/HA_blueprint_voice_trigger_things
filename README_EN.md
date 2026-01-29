# Voice Trigger Scenes / Scripts Blueprint

Trigger multiple Scenes and Scripts via voice commands using Home Assistant's Conversation platform.

## Overview

- **Multiple voice commands**: Define multiple trigger phrases, one per line
- **Unified target selection**: Scenes and Scripts combined in a single selector
- **Time conditions**: Restrict automation execution by time and weekday
- **Global conditions**: Support for additional custom conditions

## Installation

### Method 1: Manual Installation

1. Copy `voice_trigger_things.yaml` to your Home Assistant `/config/blueprints/automation/` directory
2. Reload automations or restart Home Assistant

### Method 2: Import via URL

1. Go to **Settings** > **Automations & Scenes** > **Blueprints**
2. Click **Import Blueprint**
3. Enter the blueprint URL: https://github.com/WOOWTECH/HA_blueprint_voice_trigger_things/blob/main/voice_trigger_things.yaml

## Usage Guide

### Voice Commands

Enter trigger phrases in the "Voice Commands" section, one per line:

```
Party mode
Start the party
Let's party
```

### Target Selection

Select Scenes and/or Scripts to execute in the "Target" section:

- Multiple selection supported
- Scenes and Scripts can be mixed
- System uses `homeassistant.turn_on` for unified execution

### Time Conditions (Optional)

Configure when the automation is active:

- **Start time**: Default 00:00:00
- **End time**: Default 23:59:59
- **Weekdays**: Default all days

### Global Conditions (Optional)

Add any additional conditions, such as:
- Specific device states
- Sensor values
- Template conditions

## Example Configuration

### Example 1: Party Mode

```yaml
Voice Commands:
  - Party mode
  - Start party

Targets:
  - scene.party_lights
  - script.party_music

Time Conditions:
  Start: 18:00:00
  End: 23:59:59
  Weekdays: [fri, sat]
```

### Example 2: Good Morning

```yaml
Voice Commands:
  - Good morning
  - Wake up

Targets:
  - scene.morning_lights
  - script.morning_routine

Time Conditions:
  Start: 05:00:00
  End: 10:00:00
```

## FAQ

### Q: Voice command not working?

1. Verify the Conversation integration is enabled
2. Check that voice commands match exactly (case-sensitive)
3. Confirm time conditions match current time

### Q: Can I execute Scenes and Scripts together?

Yes. The system uses `homeassistant.turn_on` service, which handles both Scene and Script entities.

### Q: How to add more voice commands?

Simply add new lines in the voice commands field. No limit on quantity.

### Q: How to set overnight time range?

Overnight ranges (e.g., 22:00 to 06:00) are not directly supported. Create two separate automations instead.

## Technical Details

- **Trigger platform**: conversation
- **Execution service**: homeassistant.turn_on
- **Execution mode**: single (only one instance at a time)

## Version Info

- **Author**: WOOW TECH CO., LTD. - Matt
- **Compatible with**: Home Assistant 2024.1+
