# Overview

The LogisticLoss radio medium aims to be more realistic as the UDGM radio medium while remaining as easily usable.

It takes its name from the fact that the logistic function (shaped as a sigmoid) is used to model the packet reception probability based on RSSI.

Features:
* Models a non-linear relationship between signal level packet reception probability
* Models the signal level as a function of distance following a standard formula from the RF propagation theory
* Adds a random level of noise (AWGN) to the signal level of each packet
* Configurable parameters: Tx range, Tx success probability (a constant), Rx sensitivity in dBm, AWGN standard deviation, RSSI level at which 50% of packets are received successfully, and the path loss exponent.
* Optional time-varying component that helps to model links whose quality changes over time. The modeling is done by adding an offset to the link RSSI; the value of this offset is modeled as a bounded random walk. This feature has configuration parameters to enable/disable it, and the minimal and maximal RSSI offset bounds.
* Visualization similar to UDGM visualization.

The Capture Effect is partially supported: only the signal from the strongest two transmitters are taken into account. (Due to Cooja complexities, it is nontrivial to do a full implementation.)   `-3 dBm` is used as the threshold for co-channel rejection: a value taken from the CC2420 datasheet. Transmission start times are not taken into account. To summarize, if the signal from the strongest transmitter is more than 3 dB stronger than the second strongest signal, the packet is received, otherwise it is not.

There is no separate setting for interference range. If the signal is outside the Tx range, it is assumed to be too weak to interfere.

Example configuration for the LogisticLoss medium from a `.csc` file: (the parameter values are the default ones, meaning that all of them could be left out from the .csc, and the some behavior achieved):

    <radiomedium>
      org.contikios.cooja.radiomediums.LogisticLoss
      <transmitting_range>50.0</transmitting_range>
      <success_ratio_tx>1.0</success_ratio_tx>
      <rx_sensitivity>-100.0</rx_sensitivity>
      <rssi_inflection_point>-92.0</rssi_inflection_point>
      <path_loss_exponent>3.0</path_loss_exponent>
      <awgn_sigma>3.0</awgn_sigma>
      <enable_time_variation>false</enable_time_variation>
      <time_variation_min_pl_db>-10.0</time_variation_min_pl_db>
      <time_variation_max_pl_db>10.0</time_variation_max_pl_db>
    </radiomedium>


# Modeling the packet reception probability

This Cooja plugin uses the logistic function to model the PRR-RSSI relationship:

    PRR(rssi) =  1.0 / (1 + exp(-(rssi - rssi_50%))),

where:
* `rssi` is the transmit power minus the path loss.
* `rssi_50%` is the signal level at which 50% packets are received;

# Modeling the received signal strength (RSSI)

To model the path loss PL_{dBm}(d) this plugin uses the log-distance path loss model:

    PL_{dBm}(d) = PL_0 + PL_t + 10 * \alpha * \log_10 (d / d_0) + NormalDistribution(0, \sigma),

where:
 *    `d_0` is the transmission range, in meters;
 *    `PL_0` is the loss at `d_0` (i.e. the Rx sensitivity, by default equal to `-100` dBm as on the TI CC2650 System-on-Chip for IEEE 802.15.4 packets);
 *    `PL_t` is the optional time-varying component;
 *    `\alpha` is the path loss exponent;
 *    `\sigma` is the standard deviation of the Additive White Gaussian Noise.

The default value of `\alpha` (the path loss exponent) is 3.0 and the default value of `\sigma` is 3.0 as well, both of which approximately correspond to "indoors, 2.4 GHz frequency" according to RF propagation theory.

If the time-varying behavior is enabled, the value of `PL_t` is changing over time. The change is within bounds `[TVPL_{min}, TVPL_{max}]`. The evolution is done in discrete steps. At the time `t`, the `PL_t` is updated as:

    PL_t = bound(PL_{t-1} + r),

where `r` is a small random value, and `bound(pl) = min(MAX_PL, max(MIN_PL, pl))`, and `MIN_PL` and `MAX_PL` are time minimum and maximum values of the time-varying path loss.

# Results

RSSI distribution based on distance:
![](http://atiselsts.github.io/cooja/rssi_from_dist.png)

Packet reception probability distribution based on RSSI:
![](http://atiselsts.github.io/cooja/prr_from_rssi.png)

Packet reception probability distribution based on distance:
![](http://atiselsts.github.io/cooja/prr_from_dist.png)

These results are obtained with numerical simulations outside Cooja, but use the same formulas.