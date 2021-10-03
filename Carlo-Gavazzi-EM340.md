Sample for the Carlo Gavazzi EM340 3 phase power analyzer.

    uart:
      id: modbus_serial
      tx_pin: D0
      rx_pin: D1
      baud_rate: 9600
      stop_bits: 1

     modbus_controller:
      uart_id: modbus_serial
      command_throttle: 500ms
      id: em340
      update_interval: never
      address: 0x0001
      sensors:
      - id: VolL1N
        name: "${dev} Voltage L1-N"
        address: 0x0000
        offset: 0
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: VolL2N
        name: "${dev} Voltage L2-N"
        address: 0x0000
        offset: 4
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: VolL3N
        name: "${dev} Voltage L3-N"
        address: 0x0000
        offset: 8
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: VolL1L2
        name: "${dev} Voltage L1-L2"
        address: 0x0000
        offset: 12
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: VolL2L3
        name: "${dev} Voltage L2-L3"
        address: 0x0000
        offset: 16
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: VolL3L1
        name: "${dev} Voltage L3-L1"
        address: 0x0000
        offset: 20
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: AmpL1
        name: "${dev} Ampere L1"
        address: 0x0000
        offset: 24
        register_count: 2
        unit_of_measurement: "A"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: current
        filters:
          - multiply: 0.001
      - id: AmpL2
        name: "${dev} Ampere L2"
        address: 0x0000
        offset: 28
        register_count: 2
        unit_of_measurement: "A"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: current
        filters:
          - multiply: 0.001
      - id: AmpL3
        name: "${dev} Ampere L3"
        address: 0x0000
        offset: 32
        register_count: 2
        unit_of_measurement: "A"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: current
        filters:
          - multiply: 0.001
      - id: kWL1
        name: "${dev} kW L1"
        address: 0x0000
        offset: 36
        register_count: 2
        unit_of_measurement: "W"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kWL2
        name: "${dev} kW L2"
        address: 0x0000
        offset: 40
        register_count: 2
        unit_of_measurement: "W"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kWL3
        name: "${dev} kW L3"
        address: 0x0000
        offset: 44
        register_count: 2
        unit_of_measurement: "W"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kVAL1
        name: "${dev} kVA L1"
        address: 0x0000
        offset: 48
        register_count: 2
        unit_of_measurement: "VA"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kVAL2
        name: "${dev} kVA L2"
        address: 0x0000
        offset: 52
        register_count: 2
        unit_of_measurement: "VA"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kVAL3
        name: "${dev} kVA L3"
        address: 0x0000
        offset: 56
        register_count: 2
        unit_of_measurement: "VA"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kvarL1
        name: "${dev} kvar L1"
        address: 0x0000
        offset: 60
        register_count: 2
        unit_of_measurement: "var"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kvarL2
        name: "${dev} kvar L2"
        address: 0x0000
        offset: 64
        register_count: 2
        unit_of_measurement: "var"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kvarL3
        name: "${dev} kvar L3"
        address: 0x0000
        offset: 68
        register_count: 2
        unit_of_measurement: "var"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: VsysLN
        name: "${dev} sys L-N"
        address: 0x0000
        offset: 72
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: VsysLL
        name: "${dev} sys L-L"
        address: 0x0000
        offset: 76
        register_count: 2
        unit_of_measurement: "V"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: voltage
        filters:
          - multiply: 0.1
      - id: kWsys
        name: "${dev} sys kW"
        address: 0x0000
        offset: 80
        register_count: 2
        unit_of_measurement: "W"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: kVAsys
        name: "${dev} sys kVA"
        address: 0x0000
        offset: 84
        register_count: 2
        unit_of_measurement: "VA"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: VARsys
        name: "${dev} sys kvar"
        address: 0x0000
        offset: 88
        register_count: 2
        unit_of_measurement: "var"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 1
        device_class: power
        filters:
          - multiply: 0.1
      - id: PFL1
        name: "${dev} PF L1"
        address: 0x002E
        offset: 0
        register_count: 1
        unit_of_measurement: "%"
        modbus_functioncode: "read_input_registers"
        value_type: S_WORD
        accuracy_decimals: 1
        device_class: power_factor
        filters:
          - multiply: 0.001
      - id: PFL2
        name: "${dev} PF L2"
        address: 0x002E
        offset: 2
        register_count: 1
        unit_of_measurement: "%"
        modbus_functioncode: "read_input_registers"
        value_type: S_WORD
        accuracy_decimals: 1
        device_class: power_factor
        filters:
          - multiply: 0.001
      - id: PFL3
        name: "${dev} PF L3"
        address: 0x002E
        offset: 4
        register_count: 1
        unit_of_measurement: "%"
        modbus_functioncode: "read_input_registers"
        value_type: S_WORD
        accuracy_decimals: 1
        device_class: power_factor
        filters:
          - multiply: 0.001
      - id: PFsys
        name: "${dev} PF sys"
        address: 0x002E
        offset: 6
        register_count: 1
        unit_of_measurement: "%"
        modbus_functioncode: "read_input_registers"
        value_type: S_WORD
        accuracy_decimals: 1
        device_class: power_factor
        filters:
          - multiply: 0.001
      - id: phasesequence
        name: "${dev} phase sequence"
        address: 0x002E
        offset: 8
        register_count: 1
        modbus_functioncode: "read_input_registers"
        value_type: S_WORD
      - id: Hz
        name: "${dev} Hz"
        address: 0x002E
        offset: 10
        register_count: 1
        unit_of_measurement: "Hz"
        modbus_functioncode: "read_input_registers"
        value_type: S_WORD
        accuracy_decimals: 1
        filters:
          - multiply: 0.1
      - id: kWhintotal
        name: "${dev} kWh in total"
        address: 0x0034
        offset: 0
        register_count: 2
        unit_of_measurement: "kWh"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 3
        device_class: energy
        state_class: total_increasing
        filters:
          - multiply: 0.1
      - id: kWhouttotal
        name: "${dev} kWh out total"
        address: 0x004E
        offset: 0
        register_count: 2
        unit_of_measurement: "kWh"
        modbus_functioncode: "read_input_registers"
        value_type: S_DWORD_R
        accuracy_decimals: 3
        device_class: energy
        state_class: total_increasing
        filters:
          - multiply: 0.1