One basic problem when dealing with neurophysiological data is the presence of multiple time units. The fundamental cause of this is related to data acquisition hardware, with multiple acquisition systems acquiring information at the same time, and at high sampling rates which may not be the same.

In this section, we will first go over the three main time units in neurophysiological data files, and then explain the mechanisms within ```nounou``` to handle these time units effectively.

#The three main time units within neurophysiological data files:

There are three main time units within neurophysiological data files:

##1. Timestamps
This is the internal absolute unit of time acquisition for fast digitization boards, for example for specifying the recording time of single unit and multiunit signals from multiple channels. Timestamps are also used for digital acquisition, for example, to aquire a stimulus timing signal, which is represented as a TTL input. The most common use of timestamps within neurophysiological computing, therefore, is to correlate the timing of point processes (such as a digital event signal) with the timing within continuously acquired signals.

Timestamps are usually in either microseconds or in units of system clock cycles, which are in the microsecond range. The zero point of timestamps can often complicate handling too---certain systems start recording at zero timestamp, but others just start at an arbitrary sytem clock count.
     In 60 min of recording, a microsecond timestamp will advance by 3,600,000,000, which already exceeds the ```Int32``` limit of 2^31 (=2,147,483,648). Therefore, timestamps must be represented by larger time units than the standard ```Int32```. The usual choice is ```Int64```, ```UInt64``` (Neuralynx), or arbitrary bit width (e.g. the combined ```UInt40``` timestamps used by the original Plexon format).

Given the large bit width and the need to accomodate ```UInt64``` (which is not natively available on the JVM and on many JVM-associated environments), ```nounou``` uses the java ```BigInteger``` object to represent timestamps. 

_One may be tempted to represent such timestamps with a standard 64-bit ```double```. This is incorrect and may lead to sporadic precision errors. For example, the [standard IEEE 754 ```double```](https://en.wikipedia.org/wiki/Floating_point) is 54-bit mantissa and an 11-bit exponent. Therefore, as the timestamp goes into the high range (of example a ```UInt64``` representation), all precision which cannot fit into 54 bits will be truncated. If a ```double``` is used to represent a ```UInt64``` timestamp using all significant bits, then the loss of precision will be up to 10 bits, i.e. 1024, and your microsecond precision will now be millisecond precision._

_This issue can cause insidious (and hard to repreoduce/debug) errors, since they do not raise any overflow or other explicit errors. This can be quite relevant when handling spike timings and for calculating metrics where spike coherence on the ~ms timescale is important. General mathematical/data programming languages (such as Matlab or Python) can complicate the problem further by automatically converting types between integer and double representations, without your knowledge._

##2. Data sample/frames
This is the most relative intuitive unit, the number of data samples (or image frames) which have elapsed. For example, your acquired continuous electrode recording may look like this:
`````
[ 0.0000, 0.1000, 0.2000, 0.3000, ...]
`````

In this case, your samples/frames would be ```[0, 1, 2, 3, ...]```. Note that ```nounou``` is 0-indexed, as is the norm within the JVM and for most programming/engineering based languages. It is important to note this, since mathematical/data languages tend to be 1-indexed, and when using ```nounou``` from such languages (such as with ```NounouW``` on Mathematica), this can lead to insidious fenceposting errors especially at the edges of data. Data samples are defined to begin at the start of the recording (or the segment). Therefore, there are not offsets.

In neurophysiology, sampling is usually assumed to be regular, and the timestamps represented by each sample/frame are usually inferred (not explicitly recorded in data). Therefore, for the example above, if the data starts at microsecond timestamp 10,000,000 and the data is sampled at 1 sample / ms (i.e. 1 kHz), the timestamps for the above data set can be inferred as follows:
`````
data: [ 0.0000, 0.1000, 0.2000, 0.3000, ...]
samples: [0, 1, 2, 3, ...]
start timestamp (microsecond): 10,000,000
sample rate: 1 sample / 1,000 microseconds
inferred sample timestamps: [10,000,000, 10,001,000, 10,002,000, 10,003,000, ...]
`````

```nounou``` handles data samples/frames (i.e. array indices) with ```Int32```. Therefore, any data which exceeds 2^31 (2,147,483,648) samples must be split into multiple data segments or structures to be handled.

##3. Absolute time
The date/time at which data was aquired. This is rarely used directly for analysis, but instead, is usually handled as metadata to interpret neurophysiological results which were calculated using the above two time units.


