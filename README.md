# Intelligent AC

<img src="https://solvise.eu/wp-content/uploads/2022/07/cropped-IMG_20220609_032549-crop-192x192.jpg" alt="Solvise logo" width="72" height="72">

**A [Solvise](https://solvise.eu/) project.**

Intelligent AC is a Home Assistant project for controlling an air conditioner from a room temperature sensor, with a matching Lovelace card.

**Status** · Design in progress. Installation instructions will follow the first testable release.

The planned integration domain is `intelligent_ac`. The matching dashboard package will be named **Intelligent AC Card**.

## Setup

Add Intelligent AC under **Settings → Devices & services** and choose the existing air conditioner entity. Select a room temperature sensor to enable smart regulation. The card can also operate a compatible air conditioner directly with its built-in temperature reading. A door or window contact and an electricity meter are optional extensions.

## Compatibility

- Smart regulation needs a `climate` entity that reports its current and target temperatures and accepts a single target temperature in heating or cooling. A room sensor must report usable temperature readings with a freshness policy appropriate to its update cadence.
- The integration reads the supported modes, target limits, step and fan speeds from Home Assistant. The first release will compensate in Heat and Cool. Other advertised modes remain available as native controls.
- A controller with optimistic reporting may only show the last command sent. Physical confirmation, remote control changes and restart behavior will be documented per device or integration.
- Each configuration entry controls one air conditioner. Before another automation can manage the same setpoint, disable smart regulation or use the integration's explicit pause mechanism.

## How regulation works

The user's room target and the device's reported target are tracked independently. In Heat and Cool the integration uses the difference between the internal and room temperatures to adjust the device target. It smooths readings, bounds the correction and spaces out changes. The air conditioner manages its own compressor. Smart regulation starts disabled and never powers on an air conditioner. Loss of the room sensor triggers a visible native fallback, followed by a gradual return once fresh readings resume.

## Dashboard card

The card shows the active room measurement, the device's reported setpoint, and the user's room target. The target uses a compact minus/plus bar. Mode and fan controls reflect the device's supported features. A switch enables smart regulation and the footer displays the other temperature source. The controller runs in Home Assistant independently of the card.

## Acceptance and release

1. Validate the configuration flow and device capability checks, target limits and units, restart recovery, manual changes, missing readings and delayed or absent confirmation with synthetic fixtures.
2. Test the controller on real equipment in heating and cooling. Check the distinct reported states and verify behavior with the dashboard closed. Publish a compatibility table that distinguishes physical tests from simulated coverage.
3. Compare energy strategies over comparable conditions using total kWh including recovery, while tracking room temperature and humidity. Test continuous maintenance at a comfortable setpoint and alternate settings during longer absences.
4. Release the integration in this repository and the card as a separate HACS Dashboard package. Validate the integration with the HACS workflow and Hassfest and the card with the HACS workflow. Test both through HACS custom repositories before requesting inclusion in the main catalog.

The implementation and examples will use synthetic entity IDs and data. A license will accompany the first source release.
