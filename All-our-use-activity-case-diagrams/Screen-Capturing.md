# 1. Screen Capturing use-Case v. 1.0

## 1.1 Brief Description

This use case a simple one. The main purpose is that the user  can select a screen/window and additionally specify an area in this view with a rectangle.

# 2. Flow of Events

## 2.1 Basic Flow

The flow how to start the screen recording is as followed

1. You need to either select a screen or window of an application.
2. Now you can start the screen capture and then the user interface will update and will show you a preview of the selected screen/window.
3. Now you can define a specific location where the information are displayed.
4. Then you need to [define the Regular Expression](/All-our-use-activity-case-diagrams/Regex-Definition).
5. And now the information will be captured, processed and provided via various interfaces.

## 2.2 Activity Diagram

![screen-recording-use-case-diagrams.png](/.attachments/screen-recording-use-case-diagrams-4061d3e7-d5ea-4530-aaf9-b49044a12a88.png)

[[/.attachments/screen-recording-use-case-diagrams-4061d3e7-d5ea-4530-aaf9-b49044a12a88.png|ALT TEXT]]

![screen-recording-use-case-diagrams.png](https://github.com/VisualGameData/VIGAD.wiki/.attachments/screen-recording-use-case-diagrams-4061d3e7-d5ea-4530-aaf9-b49044a12a88.png)

## 2.3 Feature Files

```Gherkin
Feature: Use Case Screen Capturing
  As a user
  I have a specific part of a Screen on my Computer and want to capture it for example a game. 
  I want to define an area so the program knows where it has to capture my specific part on the screen.
  Therefore I want to choose on which screen or application it should capture the screen.

  Scenario: I want to capture my screen
    Given there are no screens selected
    When I open the application
    Then I see a message that I have to define a capture area
    Then I select a screen to put my capture area on

  Scenario: I want to capture my screen
    Given there are no capture areas defined
    When I selected a screen
    Then I see a message that no capture areas are defined
    Then I define a capture area

  Scenario: I want to capture content from a game with regex
    Given there is no regex given
    When I defined a capture area
    Then I see a message that there is no regex given
    Then I see a button to add a regex

  Scenario: I want to remove a capture area
    Given there are Capture areas defined
    When I click on one area I can choose between delete and edit
    Then I click on delete
    Then the selected area disappears

  Scenario: I want to edit a capture area
    Given there are capture areas given
    When I click on one area I can choose between delete and edit
    Then I click on edit
    Then I can edit the selected area
```
<!--
[.feature File Screen Capturing]()

```Cucumber
Feature: Use Case Screen Capturing
    As a <...>
    I want to <...>

  Scenario: <...>
    Given I <...>
    When I <...>
    And I <...>
    Then <...>
    And <...>
```
-->

## 2.4 Mock-up

### 2.4.1 Initial draft

This was the first draft of creating the main view of the application with panel where and how to select a screen or a window.

[[/.attachments/image-908ae74d-fea1-4fa1-b0ab-b24352d6c323.png|Initial draft design iteration image]]

### 2.4.2 First design iteration

After another design iteration, we landed on this design, which will probably be just a temporary solution, because there probably are many things we didn't consider into this design iteration.

[[/.attachments/image-200b5f80-fb5c-4423-95be-93b24704c15c.png|First design iteration image]]

# 3. Special Requirements

**(n/a)**

# 4. Preconditions

**(n/a)**

# 5. Postconditions

**(n/a)**

# 6. Extension Points

**(n/a)**
