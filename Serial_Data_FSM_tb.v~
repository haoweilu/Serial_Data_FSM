`timescale 1ns / 1ps

module tb_serial_experiment();

	reg clk;
	reg rst_n;
	reg in;
	
	wire [7:0] output_data;

	Serial_Data_FSM FSM1(
		clk,
		rst_n,
		in,
		output_data	
	);


	always #10 clk = ~clk;

	initial begin

		$dumpfile("Serial_Data_wave.vcd");
		$dumpvars(0, tb_serial_experiment);

		clk 	= 0;
		rst_n 	= 0;
		in	= 1;
		#40;


		rst_n	= 1;
		#20;

		in	= 1;
		#20;
		
		in	= 0;#20;
		

		in	= 1;#20;
		in	= 0;#20;
		in	= 0;#20;
		in	= 0;#20;
		in	= 0;#20;
		in	= 0;#20;
		in	= 0;#20;
		in	= 0;#20;


		in	= 1;
		#20;

		in 	= 0;

		#100;

		$display("Simulation Finished");
		$finish;
		

		
	end
endmodule
