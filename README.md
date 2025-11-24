# TinyChronos - Embedded Task Management System

## Project Description

**TinyChronos** is an embedded task management and countdown timer designed for Arduino and ESP32 platforms. It allows users to load, execute, and monitor task sequences with a visual interface and audible alerts. The system supports pausing, interruption metrics, and scrolling text panels, making it ideal for personal productivity, workshops, or timed task management in embedded environments.

Key features include:

* Loading task sequences via Serial (CSV format) or SD card.
* Displaying information on a 20×4 LCD with scrolling panels.
* Managing a 9-button physical interface for pause/resume and navigation.
* Counting down tasks with accurate 1-second ISR-based timers.
* Tracking total pause duration and interruption metrics.
* Modular architecture for easy migration from Arduino Uno to ESP32 with FreeRTOS support.

## Current Phase: Phase 1

**Initial prototyping with Arduino UNO R3.**

### Current Usage

* Users can input task sequences through the Serial Monitor in the following format:

  ```csv
  TaskName1,DurationInSeconds;TaskName2,DurationInSeconds;...;
  ```

  **Example:**

  ```csv
  Work,3600;Break,180;FIN,0;
  ```
* The system parses tasks, starts the countdown for each task, and automatically transitions to the next.
* The LCD shows the current task name, remaining time, and total paused time.
* Buzzer alerts signal the end of tasks or session completion.

### Results Achieved So Far

* Successfully loads and executes multiple tasks in sequence.
* Displays scrolling and static messages clearly on the 20×4 LCD.
* Tracks and displays pause durations accurately.
* Pause/resume functionality via physical button works reliably.

The project is designed to evolve seamlessly into ESP32 development, where SD card integration, FreeRTOS tasks, and additional features will expand its capabilities.
