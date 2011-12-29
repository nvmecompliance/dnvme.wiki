The detailed design of the dnvme is thoroughly documented at "https://github.com/nvmecompliance/dnvme/tree/master/Doc". Following are the basic subsections of the design document:

1. Global structures used inside the dnvme driver have been defined at the start of the document.
2. Then we describe the reason for the members, what role they will take, what type they will be and the possible valid values for the same.
3. After that comes the section which documents every IOCTL in great detail. In this section we document every input to the IOCTL, followed by description of every output from the IOCTL. Further we have documented the low level encoding of parameters if those parameters have bit positional understanding. We also have written the pseudo code in the document which describes the implementation of respective IOCTLs. Uncertainties are limited by the time we start coding. Places where pseudo code was too long/hard to write we documented the respective algorithms.
