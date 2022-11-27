This page contains the block diagrams and files required by the Project Milestone RTL Freeze assignment. 

This page also walks through the process of running the test benches and shows the general results for the unit and integrative tests. 

For the block diagrams, I am including the initial block diagram image I turned in for the project proposal and showing the final RTL view for the whole vending machine. I am also including the rtl view of each of the individual models after synthesis.

    original block diagram
    <img width="315" alt="originalblockdiagram" src="https://user-images.githubusercontent.com/116219580/204164935-b8fc5ec9-eafc-44c6-a0c3-d342494e1680.PNG">

    vending machine block diagram from rtl viewer after design
    [vending machine rtl view.pdf](https://github.com/daduranka/ECE-6710-Vending-Machine/files/10099416/vending.machine.rtl.view.pdf)

    input_reg block diagram:
    [input_reg_ netlist view.pdf](https://github.com/daduranka/ECE-6710-Vending-Machine/files/10099423/input_reg_.netlist.view.pdf)

    coin_summer block diagram:
    [coin_summer_netlist_view.pdf](https://github.com/daduranka/ECE-6710-Vending-Machine/files/10099424/coin_summer_netlist_view.pdf)

    coin_dispenser block diagram:
    [coin_dispenser_rtl_viewer.pdf](https://github.com/daduranka/ECE-6710-Vending-Machine/files/10099425/coin_dispenser_rtl_viewer.pdf)

    amount_to_return block diagram:
    [amount_to_return_netlist.pdf](https://github.com/daduranka/ECE-6710-Vending-Machine/files/10099426/amount_to_return_netlist.pdf)

For the testbenches and test vectors necessary to run them I am including a list of the necessary files for each individual module (unit tests) and for the vending machine as a whole (integrative tests) followed by a brief set of instructions showing how to run the testbenches.
    Vending Machine:
    requires: vending_machine.v, tb_vending_machine.v, and vending_machine_testVectors.txt
    
    input_reg:
    requires: input_reg.v, tb_input_reg.v, and input_reg_testVectors.txt

    coin_summer block diagram:
    requires: coin_summer.v, tb_coin_summer.v, and coin_summer_testVectors.txt

    coin_dispenser block diagram:
    requires: coin_dispenser.v, tb_coin_dispenser.v, and coin_dispenser_testVectors.txt

    amount_to_return block diagram:
    requires: amount_to_return.v, tb_amount_to_return.v, and amount_to_return_testVectors.txt

Testbench instructions:
    The testbenches in this project make use of test vectors contained in the .txt files mentioned above. These vectors act as the inputs into the testbenches and also contain the expected output that can be compared against the calculated or actual output. If the calculated output does not equal the expected output, then an error message is printed to the terminal, eliminating the need to look at the waveforms. The errors are printed as shown below: 
![when tests fail](https://user-images.githubusercontent.com/116219580/204165651-0a443019-bb01-4103-85e7-9243cfd76c7c.PNG)

If the calculated output equals the expected output, then a message saying the test passed is printed. 

The process for running the integrative and unit tests is the same. First all of the required files for the specific module you are testing need to be added into the same project folder.  




