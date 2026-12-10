# Design-and-Implementation-of-an-Automatic-Street-Lighting-System-Using-STM32

## Aim

To design and implement an **Automatic Street Lighting System using STM32 Nucleo-L031K6** that senses the surrounding light intensity and automatically switches the streetlight **ON during dark conditions** and **OFF during bright conditions**.

---

## Components Required

- STM32 Nucleo-L031K6
- Potentiometer to simulate an LDR/light sensor
- LED to represent the streetlight
- 220 Ω resistor
- Wokwi Simulator
- Connecting wires
- Serial Monitor

---

## Theory

An **Automatic Street Lighting System** automatically controls a streetlight based on the surrounding light intensity.

In a practical system, an **LDR (Light Dependent Resistor)** is used to detect the ambient light level. In the Wokwi simulation, a **potentiometer** is used to simulate the changing output of the light sensor.

The analog output from the potentiometer is connected to **PA0**, which is configured as an ADC input of the STM32 Nucleo-L031K6.

The STM32 uses a **12-bit Analog-to-Digital Converter (ADC)** to convert the analog input voltage into a digital value between **0 and 4095**.

For this experiment:

- **Higher ADC value → Dark condition → Streetlight ON**
- **Lower ADC value → Bright condition → Streetlight OFF**

Two separate threshold values are used to prevent frequent switching of the streetlight when the light intensity is close to the switching point.

---

## Pin Configuration

| Component | STM32 Pin | Function |
|---|---|---|
| Potentiometer SIG | PA0 | ADC Input |
| Potentiometer VCC | 3.3V | Power Supply |
| Potentiometer GND | GND | Ground |
| Streetlight LED | PB3 | Digital Output |
| USART2 TX | PA2 | Serial Data Transmission |
| USART2 RX | PA15 | Serial Data Reception |

---

## Block Diagram

~~~text
        Potentiometer
       (LDR Simulation)
             |
             | Analog Signal
             v
          PA0 / ADC
             |
             v
 +--------------------------+
 | STM32 Nucleo-L031K6      |
 |                          |
 | Read Light Intensity     |
 |           |              |
 |           v              |
 | Compare with Threshold   |
 +-----------+--------------+
             |
             v
         PB3 Output
             |
             v
      Streetlight LED
             
             |
          USART2
             |
             v
       Serial Monitor
~~~

---

## Threshold Conditions

| ADC Value | Lighting Condition | Streetlight Status |
|---:|---|---|
| 0–2200 | Bright | OFF |
| 2201–2799 | Intermediate | Maintain Previous State |
| 2800–4095 | Dark | ON |

---

## Algorithm

1. Start the program.
2. Initialize the STM32 HAL library.
3. Configure the system clock.
4. Configure **PA0** as an analog input.
5. Configure **PB3** as a digital output.
6. Initialize the ADC peripheral.
7. Initialize USART2 for serial communication.
8. Read the analog value from the light sensor.
9. Convert the ADC value into a darkness percentage.
10. Compare the ADC value with the predefined threshold values.
11. If the ADC value is **2800 or greater**, switch the streetlight **ON**.
12. If the ADC value is **2200 or lower**, switch the streetlight **OFF**.
13. If the ADC value is between **2201 and 2799**, maintain the previous streetlight state.
14. Display the ADC value, darkness percentage, and streetlight status on the Serial Monitor.
15. Wait for one second.
16. Repeat the process continuously.

---

## Circuit Connections

### Potentiometer – LDR Simulation

| Potentiometer Pin | STM32 Connection |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SIG / Middle Pin | PA0 |

### Streetlight LED

| LED Terminal | STM32 Connection |
|---|---|
| Anode (+) | PB3 through 220 Ω resistor |
| Cathode (-) | GND |

---

## Circuit Diagram

~~~text
             Potentiometer
            (LDR Simulation)

          +---------------+
3.3V -----| VCC           |
GND  -----| GND           |
          | SIG           |
          +------+--------+
                 |
                 |
                PA0
                 |
                 v
       +-------------------------+
       | STM32 Nucleo-L031K6     |
       |                         |
       | PA0  -> ADC Input       |
       |                         |
       | PB3  -> LED Output      |
       |                         |
       | PA2  -> USART2 TX       |
       | PA15 -> USART2 RX       |
       +-----------+-------------+
                   |
                  PB3
                   |
                 220 Ω
                   |
                   v
                  LED
                   |
                  GND

       STM32 USART2
             |
             v
      Wokwi Serial Monitor
~~~

---

## Procedure

1. Open **Wokwi Simulator**.
2. Select the **STM32 Nucleo-L031K6** board.
3. Add a **potentiometer** to simulate the LDR/light sensor.
4. Connect the potentiometer **VCC** pin to **3.3V**.
5. Connect the potentiometer **GND** pin to **GND**.
6. Connect the potentiometer **SIG** pin to **PA0**.
7. Connect the streetlight LED to **PB3** through a **220 Ω resistor**.
8. Enter the STM32 HAL program for the Automatic Street Lighting System.
9. Compile the program.
10. Start the simulation.
11. Open the **Serial Monitor**.
12. Rotate the potentiometer to simulate different light conditions.
13. Observe the LED and the corresponding values on the Serial Monitor.
14. Verify that the LED switches ON during dark conditions and OFF during bright conditions.

---

```c

#include "main.h"
#include <stdio.h>
#include <string.h>

/* Peripheral Handles */
ADC_HandleTypeDef hadc;
UART_HandleTypeDef huart2;

/* Threshold Values */
#define DARK_THRESHOLD    2800
#define BRIGHT_THRESHOLD  2200

/* Streetlight State */
uint8_t streetlightState = 0;

/* Function Declarations */
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_ADC_Init(void);
static void MX_USART2_UART_Init(void);

void PrintLightStatus(uint32_t adcValue);

int main(void)
{
    HAL_Init();

    SystemClock_Config();

    MX_GPIO_Init();
    MX_ADC_Init();
    MX_USART2_UART_Init();

    /* Calibrate ADC */
    if (HAL_ADCEx_Calibration_Start(&hadc, ADC_SINGLE_ENDED) != HAL_OK)
    {
        Error_Handler();
    }

    while (1)
    {
        uint32_t adcValue = 0;

        /* Start ADC Conversion */
        HAL_ADC_Start(&hadc);

        /* Wait for Conversion */
        if (HAL_ADC_PollForConversion(&hadc, HAL_MAX_DELAY) == HAL_OK)
        {
            adcValue = HAL_ADC_GetValue(&hadc);
        }

        /* Stop ADC */
        HAL_ADC_Stop(&hadc);

        /* Hysteresis Logic */
        if (adcValue >= DARK_THRESHOLD)
        {
            streetlightState = 1;
        }
        else if (adcValue <= BRIGHT_THRESHOLD)
        {
            streetlightState = 0;
        }

        /* Control Streetlight LED */
        if (streetlightState == 1)
        {
            HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_SET);
        }
        else
        {
            HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_RESET);
        }

        /* Display ADC and Lighting Status */
        PrintLightStatus(adcValue);

        /* Wait for 1 Second */
        HAL_Delay(1000);
    }
}

/* Display Light Status through UART */
void PrintLightStatus(uint32_t adcValue)
{
    char message[150];

    uint32_t darkness = (adcValue * 100U) / 4095U;

    snprintf(message, sizeof(message),
             "ADC Value: %lu\r\n"
             "Darkness: %lu%%\r\n"
             "Streetlight: %s\r\n"
             "----------------------\r\n",

             (unsigned long)adcValue,
             (unsigned long)darkness,
             streetlightState ? "ON" : "OFF");

    HAL_UART_Transmit(&huart2,
                      (uint8_t *)message,
                      strlen(message),
                      HAL_MAX_DELAY);
}

/* System Clock Configuration */
void SystemClock_Config(void)
{
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};
    RCC_PeriphCLKInitTypeDef PeriphClkInit = {0};

    /* Configure HSI Clock */
    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
    RCC_OscInitStruct.HSIState = RCC_HSI_ON;
    RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;

    if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
    {
        Error_Handler();
    }

    /* Configure System Clock */
    RCC_ClkInitStruct.ClockType =
        RCC_CLOCKTYPE_HCLK |
        RCC_CLOCKTYPE_SYSCLK |
        RCC_CLOCKTYPE_PCLK1;

    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;

    if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
    {
        Error_Handler();
    }

    /* Configure ADC Clock Source */
    PeriphClkInit.PeriphClockSelection = RCC_PERIPHCLK_ADC;
    PeriphClkInit.AdcClockSelection = RCC_ADCCLKSOURCE_HSI16;

    if (HAL_RCCEx_PeriphCLKConfig(&PeriphClkInit) != HAL_OK)
    {
        Error_Handler();
    }
}

/* GPIO Configuration */
static void MX_GPIO_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    /* Enable GPIO Clocks */
    __HAL_RCC_GPIOA_CLK_ENABLE();
    __HAL_RCC_GPIOB_CLK_ENABLE();

    /* Initially turn OFF LED */
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_RESET);

    /* PA0: Analog Input */
    GPIO_InitStruct.Pin = GPIO_PIN_0;
    GPIO_InitStruct.Mode = GPIO_MODE_ANALOG;
    GPIO_InitStruct.Pull = GPIO_NOPULL;

    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /* PB3: Streetlight LED Output */
    GPIO_InitStruct.Pin = GPIO_PIN_3;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;

    HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);
}

/* ADC Configuration */
static void MX_ADC_Init(void)
{
    ADC_ChannelConfTypeDef sConfig = {0};

    /* Enable ADC Clock */
    __HAL_RCC_ADC1_CLK_ENABLE();

    /* ADC Configuration */
    hadc.Instance = ADC1;

    hadc.Init.ClockPrescaler = ADC_CLOCK_ASYNC_DIV1;
    hadc.Init.Resolution = ADC_RESOLUTION_12B;
    hadc.Init.DataAlign = ADC_DATAALIGN_RIGHT;
    hadc.Init.ScanConvMode = ADC_SCAN_DIRECTION_FORWARD;
    hadc.Init.EOCSelection = ADC_EOC_SINGLE_CONV;
    hadc.Init.LowPowerAutoWait = DISABLE;
    hadc.Init.LowPowerAutoPowerOff = DISABLE;
    hadc.Init.ContinuousConvMode = DISABLE;
    hadc.Init.DiscontinuousConvMode = DISABLE;
    hadc.Init.ExternalTrigConv = ADC_SOFTWARE_START;
    hadc.Init.ExternalTrigConvEdge = ADC_EXTERNALTRIGCONVEDGE_NONE;
    hadc.Init.DMAContinuousRequests = DISABLE;
    hadc.Init.Overrun = ADC_OVR_DATA_PRESERVED;

    if (HAL_ADC_Init(&hadc) != HAL_OK)
    {
        Error_Handler();
    }

    /* Configure ADC Channel 0 (PA0) */
    sConfig.Channel = ADC_CHANNEL_0;
    sConfig.Rank = ADC_RANK_CHANNEL_NUMBER;
    sConfig.SamplingTime = ADC_SAMPLETIME_160CYCLES_5;

    if (HAL_ADC_ConfigChannel(&hadc, &sConfig) != HAL_OK)
    {
        Error_Handler();
    }
}

/* USART2 Configuration */
static void MX_USART2_UART_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    /* Enable USART2 Clock */
    __HAL_RCC_USART2_CLK_ENABLE();
    __HAL_RCC_GPIOA_CLK_ENABLE();

    /* PA2: TX, PA15: RX */
    GPIO_InitStruct.Pin = GPIO_PIN_2 | GPIO_PIN_15;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_PP;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    GPIO_InitStruct.Alternate = GPIO_AF4_USART2;

    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /* UART Configuration */
    huart2.Instance = USART2;
    huart2.Init.BaudRate = 115200;
    huart2.Init.WordLength = UART_WORDLENGTH_8B;
    huart2.Init.StopBits = UART_STOPBITS_1;
    huart2.Init.Parity = UART_PARITY_NONE;
    huart2.Init.Mode = UART_MODE_TX_RX;
    huart2.Init.HwFlowCtl = UART_HWCONTROL_NONE;
    huart2.Init.OverSampling = UART_OVERSAMPLING_16;

    if (HAL_UART_Init(&huart2) != HAL_OK)
    {
        Error_Handler();
    }
}

/* Error Handler */
void Error_Handler(void)
{
    __disable_irq();

    while (1)
    {
    }
}

```

## Expected Output

### Bright Condition

~~~text
ADC Value: 1500
Darkness: 36%
Streetlight: OFF
~~~

### Dark Condition

~~~text
ADC Value: 3300
Darkness: 80%
Streetlight: ON
~~~

---

## Working

The potentiometer is used to simulate the operation of an **LDR light sensor**. It produces an analog voltage according to its position.

The analog signal is applied to **PA0**, which is configured as the ADC input of the STM32.

The STM32 continuously reads the ADC value and compares it with predefined threshold values.

When the ADC value is **2800 or greater**, the system considers the surroundings to be dark and switches the streetlight **ON**.

When the ADC value is **2200 or lower**, the system considers the surroundings to be bright and switches the streetlight **OFF**.

When the ADC value is between **2201 and 2799**, the previous streetlight state is maintained. This prevents rapid ON/OFF switching near the threshold.

The ADC value, darkness percentage, and streetlight status are also transmitted through **USART2** and displayed on the **Wokwi Serial Monitor**.

---

## Simulated Output
<img width="1535" height="863" alt="687123628-f230110e-2f4c-4324-8529-c7c3c9f4e86f" src="https://github.com/user-attachments/assets/26f98db0-c377-4852-a26d-f2b1adea9101" />

---
## Applications

- Automatic street lighting
- Highway lighting systems
- Campus lighting
- Garden lighting
- Parking-area lighting
- Smart city lighting systems
- Energy-efficient outdoor lighting

---

## Result

Thus, the **Automatic Street Lighting System using STM32 Nucleo-L031K6** was designed and implemented successfully. The streetlight automatically switches **ON during dark conditions** and **OFF during bright conditions** based on the simulated light-sensor input.
