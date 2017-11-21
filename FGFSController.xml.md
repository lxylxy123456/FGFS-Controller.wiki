Sample file: FGFSController.xml

Should be placed at `/usr/share/flightgear/Protocol/FGFSController.xml` (for Linux)

	<?xml version="1.0"?>
	<PropertyList>
		<generic>

			<output>
				<binary_mode>true</binary_mode>
				<line_separator>newline</line_separator>
				<var_separator>tab</var_separator>
				<preamble></preamble>
				<postamble></postamble>
				<chunk>
					<node>/controls/flight/aileron</node>
					<name>aileron</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/flight/elevator</node>
					<name>elevator</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/flight/rudder</node>
					<name>rudder</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/engines/current-engine/throttle</node>
					<name>throttle</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/engines/engine/throttle</node>
					<name>throttle</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/engines/engine[1]/throttle</node>
					<name>throttle</name>
					<type>float</type>
				</chunk>
			</output>

			<input>
				<binary_mode>true</binary_mode>
				<line_separator>newline</line_separator>
				<var_separator>tab</var_separator>
				<chunk>
					<node>/controls/flight/aileron</node>
					<name>aileron</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/flight/elevator</node>
					<name>elevator</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/flight/rudder</node>
					<name>rudder</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/engines/current-engine/throttle</node>
					<name>throttle</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/engines/engine/throttle</node>
					<name>throttle</name>
					<type>float</type>
				</chunk>
				<chunk>
					<node>/controls/engines/engine[1]/throttle</node>
					<name>throttle</name>
					<type>float</type>
				</chunk>
			</input>

		</generic>
	</PropertyList>