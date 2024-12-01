# Motivation

Sometimes can be boring to keep track of your advances at the gym. You need to stop to take notes of the weight you lifted, how many series and repetitions you've made on each one of them everyday. Besides that, it's not very easy to see the progress you've made on a notepad, you need to go to each page and check the numbers... eew...

# Proposition

THAT'S WHERE SMART GYM SOLVES YOUR PROBLEMS!! You won't even the need the effort to unlock your phone... All you'll need is to approach your RFID to the equipment and let our system do the rest. This is what you'll get using our platform:

- Keep track of your advances on the gym (weight lifted, number of series and repetitions on each equipment) with beautiful charts
- See which equipment is available on your gym at real time
- Receive personalized suggestion to boost your advances on the gym
- All of this will be protected with your individual login

# System Specifications

## Hardware

- **Switch:** Identifies when the user lifts or releases the equipment weight.
- **Seven Segment Displays:** Displays the user on the equipment the number of series, repetitions and the amount of time spent on each series.
- **Micro-controller:** Runs the firmware code.
- **Single Board Computer:** Runs an in locus service on the gym.
- **Resistors**

## Software

- **Micro-controller firmware**: Counts the number of series, repetitions, read the weight lifted, send the data to the gym service and interact with the seven segment displays.
- **Gym Service**: The Gym Service validates user membership, collects and verifies workout data from machines for cloud storage, synchronizes RFID data for accurate tracking, and implements a circuit breaker to manage system failures and ensure smooth operations.
- **Cloud service**: The Cloud Service enables user registration and authentication via email or third-party services, tracks gym equipment usage and progress, provides soft real-time equipment availability, offers personalized insights and analytics on user performance, and sends notifications for improvements or equipment status updates.
