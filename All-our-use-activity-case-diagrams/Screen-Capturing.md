# 1. Screen Capturing use-Case v. 1.0

## 1.1 Brief Description

This use case is straightforward. The primary objective is to allow the user to choose a screen or window and define a rectangular area within this view.

# 2. Flow of Events

## 2.1 Basic Flow

The process for starting screen recording is as follows:

1. Choose a screen or window from an application.
2. Initiate the screen capture process, and the user interface will update and display a preview of the selected screen/window.
3. Define the specific location where the information will be displayed.
4. Define the regular expression by referring to the documentation provided [here](https://github.com/VisualGameData/VIGAD/wiki/Regex-Definition).
5. The information will be captured, processed, and made available through various interfaces.

## 2.2 Activity Diagram

[[/.attachments/screen-recording-use-case.png|Screen capturing activity diagram]]

## 2.3 Feature Files

```Gherkin
Feature: Use Case Screen Capturing
  As a user
  I want to capture the data from my capture areas as easy as possible.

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
```

## 2.4 Mock-up

### 2.4.1 Initial draft

This is the initial draft for creating the primary view of the application, including a panel for selecting a screen or window and defining their properties.

[[/.attachments/image-908ae74d-fea1-4fa1-b0ab-b24352d6c323.png|Initial draft design iteration image]]

### 2.4.2 First design iteration

After further design iterations, we have settled on this design, which may only serve as a temporary solution, as there may be various aspects that we have yet to consider in future iterations.

[[/.attachments/image-200b5f80-fb5c-4423-95be-93b24704c15c.png|First design iteration image]]

### 2.4.3 MVP design 

We finally settled on a design which is perfect for the MVP.

![image](https://user-images.githubusercontent.com/70775490/207870011-5455fb6b-504e-460e-b6a6-6e38bbc688a6.png)

## 2.5 Functional Points Calculation 

![grafik](https://user-images.githubusercontent.com/98357681/234853671-55e7b6dd-4dee-41b4-a6df-26b8633b2f79.png)


# 3. Special Requirements

**(n/a)**

# 4. Preconditions

**(n/a)**

# 5. Postconditions

**(n/a)**

# 6. Extension Points

**(n/a)**
