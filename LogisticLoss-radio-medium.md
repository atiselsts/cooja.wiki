# Overview

The LogisticLoss radio medium aims to be more realistic as the UDGM radio medium while remaining as easily usable.

It takes its name from the fact that the logistic function (shaped as a sigmoid) is used to model the packet reception probability based on RSSI.

Features:
* Models a non-linear relationship between signal level packet reception probability
* Models the signal level as a function of distance following a standard formula from the RF propagation theory
* Adds a random level of noise (AWGN) to the signal level of each packet
* Configurable parameters: Tx range, Tx success probability (a constant), Rx sensitivity in dBm, AWGN standard deviation, RSSI level at which 50% of packets are received successfully, and the path loss exponent.
* Visualization similar to UDGM visualization

The Capture Effect is partially supported: only the signal from the strongest two transmitters are taken into account. (Due to Cooja complexities, it is nontrivial to do a full implementation.)   `-3 dBm` is used as the threshold for co-channel rejection: a value taken from the CC2420 datasheet. Transmission start times are not taken into account. To summarize, if the signal from the strongest transmitter is more than 3 dB stronger than the second strongest signal, the packet is received, otherwise it is not.

There is no separate setting for interference range. If the signal is outside the Tx range, it is assumed to be too weak to interfere.

# Modeling the packet reception probability

This Cooja plugin uses the logistic function to model the PRR-RSSI relationship:

    PRR(rssi) =  1.0 / (1 + exp(-(rssi - rssi_50%))),

where:
* `rssi` is the transmit power minus the path loss.
* `rssi_50%` is the signal level at which 50% packets are received;

# Modeling the received signal strength (RSSI)

To model the path loss PL_{dBm}(d) this plugin uses the log-distance path loss model:

    PL_{dBm}(d) = PL_0 + 10 * \alpha * \log_10 (d / d_0) + NormalDistribution(0, \sigma),

where:
 *    `d_0` is the transmission range in meters;
 *    `PL_0` is the loss at `d_0` (i.e. the Rx sensitivity, by default equal to `-100` dBm as on the TI CC2650 System-on-Chip for IEEE 802.15.4 packets)
 *    `\alpha` is the path loss exponent;
 *    `\sigma` is the standard deviation of the Additive White Gaussian Noise.

The default value of `\alpha` (the path loss exponent) is 3.0 and the default value of `\sigma` is 3.0 as well, both of which approximately correspond to "indoors, 2.4 GHz frequency" according to RF propagation theory.

# Results

RSSI distribution based on distance:
![](http://atiselsts.github.io/cooja/rssi_from_dist.png)

Packet reception probability distribution based on RSSI:
![](http://atiselsts.github.io/cooja/prr_from_rssi.png)

Packet reception probability distribution based on distance:
![](http://atiselsts.github.io/cooja/prr_from_dist.png)

These results are obtained with numerical simulations outside Cooja, but use the same formulas.