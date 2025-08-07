# HC-SR04 Ultrasonic Sensor with STM32L4R9AI Discovery Board

This project demonstrates interfacing the HC-SR04 ultrasonic distance sensor with the STM32L4R9AI Discovery Board using STM32 HAL library. The sensor provides real-time distance measurements with centimeter precision.

## 🔧 Hardware Requirements

- **STM32L4R9AI Discovery Board** (STM32L4R9I-DISCO)
- **HC-SR04 Ultrasonic Sensor**
- **Jumper Wires**
- **Breadboard** (optional)
- **USB Cable** for programming and power

## 📌 Pin Configuration

| HC-SR04 Pin | STM32L4R9AI Pin | Arduino Connector | GPIO Pin | Function |
|-------------|-----------------|-------------------|----------|----------|
| VCC         | 5V              | -                 | -        | Power Supply |
| GND         | GND             | -                 | -        | Ground |
| Trig        | ARD_D0          | D0                | PC0      | Trigger Output |
| Echo        | ARD_D1          | D1                | PC1      | Echo Input |

## ✨ Features

- **Real-time Distance Measurement**: Continuous distance readings in centimeters
- **High Precision**: Measurements accurate to within ±3mm
- **Serial Output**: Results displayed via SWV Data Console or UART


## 🚀 Setup Instructions

### 1. Hardware Setup
1. Connect the HC-SR04 sensor to the STM32L4R9AI Discovery Board as per the pin configuration table
2. Ensure proper power supply (5V for HC-SR04)
3. Connect USB cable to the ST-LINK port for programming

### 2. Software Setup
1. **STM32CubeMX Configuration**:
   - Configure PC0 as GPIO Output (Trigger)
   - Configure PC1 as GPIO Input (Echo)
   - Enable USART1 for serial communication (optional)
   - Set system clock to 120MHz

2. **Development Environment**:
   - STM32CubeIDE or compatible IDE
   - STM32 HAL Library
   - SWV (Serial Wire Viewer) enabled for console output

3. **Build and Flash**:
   ```bash
   # Build the project
   make clean && make all
   
   # Flash to the board
   make flash
   ```

## 💻 Usage

1. Power on the STM32L4R9AI Discovery Board
2. Open SWV Data Console in STM32CubeIDE
3. The sensor will start measuring distances automatically
4. Distance readings are displayed every 500ms

### Code Integration
```c
// Get single distance measurement
float distance = HC_SR04_GetDistance();

// Print distance
printf("Distance: %.2f cm\r\n", distance);
```

## 📊 Sample Output

```
HC-SR04 Ultrasonic Sensor Ready
Distance measurements in cm:
Distance: 37.35 cm
Distance: 37.35 cm
Distance: 37.38 cm
Distance: 57.58 cm
Distance: 38.76 cm
Distance: 36.69 cm
Distance: 50.80 cm
Distance: 36.92 cm
Distance: 101.69 cm
Distance: 57.48 cm
Distance: 57.51 cm
Distance: 55.32 cm
Distance: 75.51 cm
Distance: 72.18 cm
Distance: 47.70 cm
Distance: 10.06 cm
```

## 📁 Code Structure

```
src/
├── main.c                 # Main application code
├── hc_sr04.c             # HC-SR04 driver functions
├── hc_sr04.h             # Header file with function prototypes
├── stm32l4xx_it.c        # Interrupt handlers
├── stm32l4xx_hal_msp.c   # MSP initialization
└── system_stm32l4xx.c    # System configuration

Inc/
├── main.h                # Main header file
├── hc_sr04.h            # HC-SR04 driver header
└── stm32l4xx_hal_conf.h  # HAL configuration
```

## 🔧 Key Functions

### `HC_SR04_GetDistance()`
Main function to get distance measurement from the sensor.

**Returns**: `float` - Distance in centimeters

### `delay_us(uint16_t us)`
Microsecond delay function using SysTick timer.

**Parameters**: 
- `us`: Delay time in microseconds

### Alternative Timer-Based Implementation
For higher precision timing, uncomment `#define USE_TIMER_FOR_MICROSECONDS` and use timer-based functions.

## 🛠️ Troubleshooting

### Common Issues

1. **No Distance Readings**
   - Check wiring connections
   - Verify 5V power supply to HC-SR04
   - Ensure proper GPIO configuration in CubeMX

2. **Inaccurate Readings**
   - Check for electromagnetic interference
   - Ensure stable power supply
   - Verify timing accuracy (consider using timer-based delays)

3. **No Serial Output**
   - Verify SWV configuration in debug settings
   - Check UART configuration if using UART output
   - Ensure printf redirection is properly implemented

### Performance Optimization

- Use timer-based microsecond delays for better accuracy
- Implement interrupt-driven measurements for real-time applications
- Add filtering algorithms for noisy environments

## 📈 Technical Specifications

- **Measurement Range**: 2cm - 400cm
- **Accuracy**: ±3mm
- **Resolution**: 0.3cm
- **Update Rate**: 2Hz (configurable)
- **Operating Voltage**: 5V DC
- **Operating Current**: 15mA
- **Operating Frequency**: 40kHz

## 🔄 Future Enhancements

- [ ] Multi-sensor support
- [ ] Data logging to SD card
- [ ] Bluetooth/WiFi connectivity
- [ ] Advanced filtering algorithms
- [ ] Interrupt-based measurements
- [ ] Low-power sleep modes

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## 📧 Contact

For questions or support, please open an issue in the GitHub repository.

---

**Note**: This project is designed for educational and prototyping purposes. For production use, additional considerations for EMI, temperature compensation, and error handling may be required.