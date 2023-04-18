# 1. Session Fetch use-Case v. 1.0

## 1.1 Brief Description

With this use case the user can see how to interact with the Web API and what data he will recieve. Either the gathered data from the capture area or the regex settings.

# 2. Flow of Events

## 2.1 Basic Flow

This is a very simple flow.

1. The User of the 3rd party application has to do a GET HTTP Request to the Web API endpoint with the proper key which the user of the data will provide
2. The Web API will validate the provided Key for security reasons
3. Then the Data will be retrieved and afterwards send to the user/3rd party
4. The 3rd party user will then use the data for any idea he wants

## 2.2 Activity Diagram

![Session Fetch Use Case Diagram](./.attachments/Session-Fetch-Use-Case-Diagram.svg)

## 2.3 Feature Files

```Cucumber
Feature: Use Case Create Session
    As a user
    I want to be able to retrieve data from other user and build things onto of this data

  Scenario: Provides invalid Key in URL
    Given the provided URL
    Then the Web API will invalidate the URL and the Key and then will return 403 for an unautherized access

  Scenario: Provides valid Key in URL
    Given the provided URL
    Then the Web API will validate the provided url with key
    AND will return the requested data to the user
```

## 2.4 Mock-up

There is no mock-up because it describes the way how people would interact with the api.

# 3. Special Requirements

**(n/a)**

# 4. Preconditions

**(n/a)**

# 5. Postconditions

**(n/a)**

# 6. Extension Points

**(n/a)**
