# Welcome to the opticon_scanner wiki!
This project provides refurbishment support for the Opticon 3002i (and perhaps all Opticon products). This library wraps commands for the scanner to allow easy script style refurbishment. Currently you can inspect the ```opticon_scanner.gemspec``` in the ```/``` directory, which will tell you the current version of the project. 

The most important class in the ```opticon_scanner``` gem is the ```Opticon``` class in the ```/lib``` directory. This class helps us communicate directly with the scanner using simple easy to use commands to refurbish. 

```ruby
require 'opticon_scanner'

# Choose scanner by device
opticon = Opticon.new '/dev/ttyUSB0'
opticon.run :good_beep

# Choose scanner by serial number (auto detection)
Opticon["000698"].run :good_beep
#    or
Opticon[698].run :good_beep

#Detect all scanners (happens automatically in some cases
Opticon.search
```

There are a large amount of commands which can be found in the ```lib/commands``` directory. The names of each command can be matched in the Universal Menu Book for a description.

Useful Commands
* ```:get_settings``` -> returns a string of settings on the device.
* ```:get_version``` -> returns a string of the version
* ```:get_scans``` -> returns a string of all scans on the device.
* ```:enable_presentation_mode``` -> turns on the scanners presentation mode
* ```:set_time [time value]``` -> sets the time on the scanner
* ```:set_bluetooth_name [name]``` -> sets the bluetooth name of the scanner
* ```:set_bluetooth_address [MAC]``` -> sets the remote bluetooth address of the scanner.
```ruby
opticon.run(:set_time, "20160210030000") #string value YYYYMMDDhhmmss 2016-02-10-03-00-00
opticon.run(:set_time, Time.now) #Time object
```

### Settings Hash
The ```Opticon``` object has an integrated hash for storing settings.

```ruby
require 'opticon_scanner'

Opticon[123][:os_ver] #=> "TC02J04"
Opticon[123][:handshake_mode] #=> :no_handshake
Opticon[123][:local_bluetooth_name] #=> "OPTICON"
Opticon[123][:local_bluetooth_address #=> "001122334455"
```

Settings are automatically refreshed if certain commands are run (EX :set_bluetooth_name, :set_bluetooth_pin). One can force a settings refresh by
```ruby
Opticon[123].refresh_settings

```
## Mass Refurb
A useful feature of ```opticon_scanner``` is the ability to massively refurbish all scanners connected to a computer. The library provides auto-magic(r) multi-platform device recognition wrapped in simple to use commands.

To search for scanners use ```Opticon.search``` which will start the process off finding scanners. It may be best to have other serial devices unplugged but, the gem should automatically know it's not a scanner based on responses. ```Opticon.search``` returns the number of scanners that are now in ```Opticon.scanners``` which is where all the scanners are kept. From here we can begin to invoke and set up ```OpticonRefurbisher```.

For a good example of a refurb sheet visit [refurbs/defaults.rb](https://github.com/redcodefinal/opticon_scanner/blob/master/refurbs/defaults.rb).

### Basic layout
```ruby
OpticonRefurbs.add :refurb_name do
  run :command_1
  run :command_2
end
```

Here we create a refurb called ```:refurb_name```. which we can now run on all connected scanners by using ```OpticonRefurbisher.run_all :refurb_name```. All refurbs should end up in the refurbs directory and are included automatically after ```OpticonRefurbisher``` loads.

:warning: Warning 1: Be aware, ```OpticonRefurbisher```, just like ```Opticon.search``` is threaded and should not be used with non-thread safe contexts. You cannot add non-thread safe code into ```OpticonRefurbisher.add``` blocks.

### Write Once Refurb
A big feature of this library is to be able to provide "write once refurbs" which is writing only one document for refurbishment but can be output in different ways. 
Examples:
```ruby
require 'opticon_scanner'

# Refurb all units
OpticonRefurbisher.run_all :defaults

# Refurb one unit
OpticonRefurbisher.run_on_sn "000123", :defaults

# Make a barcode sheet
# returns and array of barcodes
OpticonBarcodes.make_sheet :defaults

```

## Setup and Installation
Instructions for setup.

###Windows
The Windows platform can be a bit more difficult to set up than Linux but, once you have the configuration done it should work all the time. Here are some steps to ease the pain.

1. Get [RubyInstaller 2.2.4](http://rubyinstaller.org/downloads/) and it's DevKit(Also on the same page). Make sure to download for your CPU architecture. You will need the DevKit because Windows doesn't have built in building tools for compiling natively. RubyInstaller does the ruby compiling for you, DevKit compiles gcc and make for Windows.
2. Install RubyInstaller, then run the DevKit Installer. The DevKit installer will extract to a folder you specify.
3. Open a CMD Prompt with ruby (if during the RubyInstaller you checked "Add executables to PATH" then you only need to use a regular CMD prompt)
4. cd into your DevKit folder
5. Run ```ruby dk.rb init```. In the folder you should now have a config.yml file with a path to your installed ruby. If it does not, check out [this page](stackoverflow.com/questions/20810653/how-do-i-configure-config-yml-so-that-i-can-install-devkit) on how to add it yourself.
6. Now run ```ruby dk.rb install```
7. You should have everything you need to start installing necessary gems.
8. Download the opticon_scanner source and the release gem. We are downloading the source because it has the listing of gems we need to install
9. cd into the source directory
10. Run ```gem install bundle```. Bundle is your friend for installing all the dependencies you need.
11. Once done you can then run ```bundle install```
12. It will then install all the gems listed in the [Gemfile](https://github.com/redcodefinal/opticon_scanner/blob/master/Gemfile).
13. Build the gem by using ```gem build opticon_scanner.spec```
13. Now cd to the directory where you are keeping the opticon_scanner-x.x.xXXXXX.gem. Run ```gem install ./opticon_scanner-x.x.xXXXX.gem```
14. Gem should install without a hitch.
15. Run ```irb```
16. Type ```require 'opticon_scanner'```, this should produce no errors and return true.
18. Type ```Opticon["######"].run :good_beep```, (put the devices serial number in for the #) you should hear the scanner with that serial number scanner beep
19. Type ```Opticon["######"].run :trigger```, a scanner should light up and flash the reader
20. Type ```Opticon.each {|n| n.run :trigger}```, all the scanners should light up.
21. Celebrate! You did it!

### Linux
1. Install RVM
2. gem install bundle
3. bundle install
4. gem build opticon_scanner.gemspec
4. install the gem
5. run ```rvmsudo drivers/linux/enable_drivers.rb```
5. rejoice, you did it.

## WebGUI
The opticon_scanner gem has a GUI built on top of it using [Sinatra](http://sinatrarb.com). This GUI is useless right now but once it gains some features it will be a useful tool for quickly refurbishing via GUI instead of IRB. To install it, download the WebGUIrepo and cd into it, run ```bundle install``` (You should already have bundle.) It should then install all the gems. For some strange reason Sinatra's ri docs take a long time to install. Once done, just open up your console, cd to the WebGUI directory, then run ```ruby main.rb```. The console should say something about Sinatra taking the stage. You can navigate to the WebGUI by opening up your browser and pointing it to localhost:8080. 

