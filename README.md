# Pulsemint Fitness Challenge Smart Contract

## Overview

**Pulsemint** is a blockchain-based fitness challenge smart contract that enables users to create, join, and complete fitness competitions. Participants track their progress (e.g., steps or calories) and earn tokenized incentives when they successfully meet challenge targets.

## Features

* **Challenge Creation**: Organizers can launch fitness competitions with a defined target, start time, and end time.
* **Participation**: Users can join active challenges before they finish.
* **Progress Tracking**: Participants submit progress values that represent activity metrics.
* **Rewards**: Users who meet or exceed challenge targets at the end can claim token rewards.
* **Validation Rules**: Limits on targets, timespans, and advancement values ensure fairness and contract stability.
* **Incentives**: Supports an external reward token contract for payouts.

## Data Structures

* **competitions**: Stores details about each challenge (organizer, target, duration, members, finishers).
* **participant-advancement**: Records individual progress values for each competition.

## Constants

* **Target Range**: 1 to 1,000,000 (steps/calories/etc).
* **Timespan Range**: 1 day (1,440 blocks) to 1 year (525,600 blocks).
* **Max Advancement**: 1,000,000.
* **Default Reward**: 100 tokens from the incentive token contract.

## Error Codes

* `u1`: Challenge not yet launched.
* `u2`: Challenge already finished.
* `u3`: Already a member of the competition.
* `u4`: Not a member of the competition.
* `u5`: Target not reached.
* `u6`: Token transfer unsuccessful.
* `u7`: Invalid target value.
* `u8`: Invalid timespan.
* `u9`: Invalid advancement value.
* `u10`: Invalid competition.
* `u11`: Invalid incentive token contract.

## Functions

### Public

* `create-competition (target launch-time finish-time)`: Launch a new competition.
* `join-competition (competition-id)`: Join a running competition.
* `submit-advancement (competition-id advancement)`: Record progress for a participant.
* `claim-incentive (competition-id incentive-token-contract)`: Claim reward tokens if the participant met the challenge target.

### Private

* `validate-incentive-token (incentive-token-contract)`: Ensures that the incentive token contract matches the expected contract address.
* `contains? (collection participant)`: Utility function to check list membership.

### Read-only

* `get-competition-details (competition-id)`: Retrieve competition details.
* `get-participant-advancement (participant competition-id)`: Retrieve a participant’s progress.

## Usage

1. **Organizer**: Creates a challenge with a valid target, start time, and end time.
2. **Participants**: Join before the challenge ends and submit their progress.
3. **Completion**: At the end, participants who reached or exceeded the target can claim rewards.
4. **Incentive Token**: Rewards are transferred from the designated token contract to finishers.

Pulsemint combines gamified fitness challenges with tokenized rewards, promoting health and accountability through decentralized incentives.
