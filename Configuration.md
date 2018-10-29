CREM's configuration model is one of '[convention over configuration](https://en.wikipedia.org/wiki/Convention_over_configuration)'. A configuration file can be very small, if you're happy to accept default settings by not supplying a configuration item.  

CREM configuration files are expressed in the [TOML standard](https://github.com/toml-lang/toml).  If you're familiar with Windows INI files, TOML is a close cousin, with all the nasties of typical INI files removed. 

There are currently two types of CREM configuration file, "Server Configuration" and "Scenario Configuration" Each type is described in the following sub-sections.

## Server Configuration

    ApiPort = 9090                 # Default port: 2020
    AdminPort = 9091               # Default port: 2021
    CacheMaximumAgeInSeconds = 5   # Default: 10 seconds
    JobQueueLength = 5             # Default queue length: 1

    [[Loggers]]
    Name = "DefaultServerLogger" 
    [Loggers.LogLevelDestinations]
    Debugging = "StandardOutput"   # "Discarded"  (Default) | "StandardOutput" | "StandardError"

When CREM is supplied server configuration, it runs as a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) service, offering a URL-based API, allowing web-based applications to submit and manage scenarios (see scenario configuration below) as "Jobs". Jobs are best viewed as a "container" that manages the life-cycle of a scenario. 

Server Configuration items are described in more detail below:

#### ApiPort and AdminPort

Separate ports are configurable for Admin calls versus API calls (described on the API wiki page-- TBD).  This allows administrators of the service to apply different security policies to managing the running service if necessary.

#### CacheMaximumAgeInSeconds

For any responses that are would benefit from client-side caching, the config item "CacheMaximumAgeInSeconds" allows the CREM server to report to clients how long to cache results client-side before considering them stale.

#### JobQueueLength

The server also allows the lob job queue length to be modified.  By default a job queue length of 1 is applicable, meaning that attempts to add a 2nd job while one is still running will see the server respond with "server busy". 

The CREM server runs only a single job at a time, given that a job may specify a scenario that in turn, may have several concurrent runs going.  If an administrator is expecting congestion in terms of job submission, increasing this config item's value would at least allow the server to cache incoming job requests.  

## Scenario Configuration

Currently a full model scenario is defined with a single config file.  Below is an example minimal configuration describing a scenario:

    [[SolutionExplorers]]
    Type = "DumbSolutionExplorer"
    Name = "validConfig"
     
    [Annealer]
    StartingTemperature = 10.0
    CoolingFactor =  0.99
    MaximumIterations = 5
    SolutionExplorer = "validConfig"

Loosely stated, we have configuration for a scenario using the default annealer (discussed later).  This annealer needs values for Starting temperature, cooling factor, and maximum iterations defined.  It also needs to be told the type of solution explorer it needs to use.  We choose a "DumbSolutionExplorer", and give it a name that the annealer can reference it with.  

When run, this annealer will use the "validConfig" solution explorer to seek optimised solutions for a DumbSolutionExplorer, iterating 5 times, starting with a temperature of 10, and cooling that temperature by 0.99 on each iteration. 

Things can get a lot more complex.  In fact, if it's something you would reasonably want to re-configure, the CRM approach is that you'll be able to. To give you an idea of how richly configured a scenario can be, here's an example that we won't describe just yet: 

	ScenarioName = "Example Rich Valid Configuration"
	RunNumber = 2
	MaximumConcurrentRunNumber = 2

	[[Loggers]]
	Name = "HumanAudienceLogger"

	[[Loggers]]
	Name = "MachineAudienceLogger"
	Type = "BareBones"
	Formatter = "JSON"
	[Loggers.LogLevelDestinations]
	Annealing = "Discarded"

	[[Loggers]]
	Name = "FullyDescribedButDiscardedLogger"
	Type = "NativeLibrary"          # "NativeLibrary" (default) | "BareBones"
	Formatter = "NameValuePair"     # "JSON" | "NameValuePair" | "RawMessage" (default)
	[Loggers.LogLevelDestinations]
	Debugging = "StandardError"     # "Discarded"  (Default) | "StandardOutput" | "StandardError"
	Information = "StandardOutput"  # "Discarded"  | "StandardOutput"  (Default) | "StandardError"
	Warnings = "StandardOutput"     # "Discarded"  | "StandardOutput"  (Default) | "StandardError"
	Errors = "StandardError"        # "Discarded"  | "StandardOutput" | "StandardError" (Default)
	Annealing = "Discarded"         # "Discarded"  | "StandardOutput" (Default) | "StandardError"

	[[AnnealingObservers]]
	Type = "MessageObserver" # "AttributeObserver" | "MessageObserver" (default)
	IterationFilter = "EveryNumberOfIterations" # "EveryNumberOfIterations" | "EveryElapsedSeconds" | "EveryPercentileOfFinishedIterations"
	NumberOfIterations = 200 # 200

	[[AnnealingObservers]]
	Type = "AttributeObserver"
	Logger = "MachineAudienceLogger"
	IterationFilter = "EveryElapsedSeconds" # "EveryNumberOfIterations" | "EveryElapsedSeconds" | "EveryPercentileOfFinishedIterations" (default)
	SecondsBetweenEvents = 1

	[[AnnealingObservers]]
	Type = "MessageObserver" # "AttributeObserver" | "MessageObserver" (default)
	IterationFilter = "EveryPercentileOfFinishedIterations" # "EveryNumberOfIterations" | "EveryElapsedSeconds" | "EveryPercentileOfFinishedIterations"
	PercentileOfIterations = 10.0

	[[SolutionExplorers]]
	Type = "DumbSolutionExplorer"
	Name = "DoraTheExplorer"

	[Annealer]
	Type = "ElapsedTimeTracking"  # "ElapsedTimeTracking" (default) | "Simple"
	StartingTemperature = 50.0 #50
	CoolingFactor =  0.995  # 0.995
	MaximumIterations = 2_000 # 2000
	SolutionExplorer = "DoraTheExplorer"
	EventNotifier = "Concurrent"  # "Synchronous" | Concurrent"

## Logging Configuration
