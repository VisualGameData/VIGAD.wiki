# 1. Session Fetch use-Case v. 1.0

## 1.1 Brief Description

Description

# 2. Flow of Events

## 2.1 Basic Flow

Description

## 2.2 Activity Diagram

![Session Fetch Use Case Diagram](./.attachments/Session-Fetch-Use-Case-Diagram.svg)

## 2.3 Feature Files

```Cucumber
Feature: Use Case Create Session
    As a user
    I want to be able to share the data and the regex settings 
    from my capture groups and the data which is gathered from 
    the systems so other people could access those.

  Scenario: There is no session open
    Given that the user didn't setup the session
    When I click a button to see the session settings its not setup

  Scenario: I want to share data which the system collects
    Given I have a setup capture areas which have regex defined to gather informations
    When I open the sessions menu
    Then I can decide what to share (data, regex settings)
    And I can generate a Key for accessin the session for the data
```

## 2.4 Mock-up

**tbd**

# 3. Special Requirements

**(n/a)**

# 4. Preconditions

**(n/a)**

# 5. Postconditions

**(n/a)**

# 6. Extension Points

**(n/a)**
