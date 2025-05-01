Welcome to the AutoEq wiki! Here you'll find answers to questions like [how does AutoEq work](https://github.com/jaakkopasanen/AutoEq/wiki/How-Does-AutoEq-Work%3F), [which equalizer should I use](https://github.com/jaakkopasanen/AutoEq/wiki/Choosing-an-Equalizer-App) and the ones below.

## My headphones are not in AutoEq, can you add them?
AutoEq works based on headphone measurements but the measurements come from other people. So if none of the supported sources include measurements for the headphone model, it can't be added to AutoEq. Sometimes a headphone has been measured already but hasn't been added to AutoEq yet. In this case open a new [issue](https://github.com/jaakkopasanen/AutoEq/issues) and provide a link to the measurement in the source site (Crinacle, oratory1990, Rtings, ...).

It might still be possible for you to use AutoEq with your headphones if you manage to find a frequency resonse graph for them. You can use [WebPlotDigitizer](https://apps.automeris.io/wpd/) to digitize the image to a CSV file which you can then import to AutoEq. See [the guide](https://medium.com/@jaakkopasanen/make-your-headphones-sound-supreme-1cbd567832a9) for more detailed instructions.

## Which mode / switch / preset was used for my headphone?
Some headphones can be "tuned" by the user either by a physical switch, slider or filter or by selecting a different profile the headphone's companion mobile app. Often the mode is mentioned in parenthesis in the headphone name but not always. If it's not clear which one was used, it's not mentioned in the headphone name in the source site and you should go look for an answer in the site itself. Checking all headphone measurements manually is unfortunately not possible for this project.

## Can I use AutoEq to simulate a different headphone?
Yes, absolutely! This is easiest in the web app:

1. Select the headphone you wish to simulate
2. Click 🎧 button in the sound signature box (click "show advanced"). This copies the current error curve as sound signature, which is added to target curve.
3. Select the headphone you're going to use

That's it. It's really that easy. Perhaps the headphone you're simulating doesn't have enough bass but this part you wouldn't like to simulate, in this case lower the bass boost after step 2 and dial in the desired bass boost after step 3.

This simulation is based on the idea that headphone's "sound" is it's deviation from neutral target. AutoEq web app switches the targets automatically when selecting measurements for different types of headphones or from different sources so the "neutral" is always kept as an anchoring point.

## How can I reproduce the results?
Once upon a time the only way to use AutoEq was with it's command line interface where you had to dial in all the parameter values manually and knowing which values were used for the precomputed results was only for people who knew which Python file to look in.

Nowadays things are simpler with the web app. The (mostly) same parameters are automatically selected in the web app as what are used for the pre-computed results in the Github repository. Previously pre-computed results included less bass boost than what Harman targets ask for but this was also changed recently. The main difference with parameters is that pre-computed results use 6 dB for the max gain while the web app has 12 dB.

The current up to date parameters for the results hosted in Github can be deciphered from the Update Results section of [db.ipynb](https://github.com/jaakkopasanen/AutoEq/blob/master/dbtools/db.ipynb).

## Why are the profiles different than in oratory1990's PDFs?
AutoEq uses measurements done by oratory1990 but not the equalizer profiles. The equalizer profiles in AutoEq are created automatically by the AutoEq algorithms while oratory1990 tunes the profiles by ear.

## Why are the profiles different on [autoeq.app](https://autoeq.app) than in Github?
The profiles in the Github repository have been tailored to serve as many users using as many different eq apps and devices as possible. The maximum gain has been limited in the Github's profiles to +6dB, because some user's might not have enough gain in their amplifier to compensate for more. The Github's profiles also have parameteric equalizer split into two filter sets. The first five filters are usable independently. The default values for the eq optimizer on [autoeq.app](https://autoeq.app) are a bit different because the user is able to change them. The default max gain is at +12dB and the parametric equalizer filter configuration depends on the selected eq app.

## My Equalizer App Is Missing
[autoeq.app](https://autoeq.app) has a fairly extensive list of eq apps covered, but definitely not all. It is in fact not the goal of this project to provide a custom eq app configs for every existing eq app, but rather the aim is to have a good coverage of the market share while keeping the number of eq app limited for simplicity's sake.

If your favorite eq app is missing, you can still create equalizer profiles for your headphones and the eq app. Easiest approach is to select an equivalent eq app and see if that produces results that are compatible with your app. For example 

**10-band Graphic Eq** and **31-band Graphic Eq** are generic graphic (fixed frequency slider) equalizer apps with standard frequencies. If you're using a graphic equalizer, you'll find suitable options in either of these. In case your app doesn't have big enough gain range (you can't set the slider high or low enough), simply use the maximum of minimum value you can.

**EqualizerAPO Parametric Eq** is a very standard parametric eq. Most parameteric equalizer as more or less similar in terms of how the filters can be configured and so the chances are very high that if you select this option, the profile can be configured in your eq app.

**Convolution Eq** is a generic option for producing FIR filters for any convolution based eq app. If your app is a convolution engine, you'll be able to use this one.

### Custom Parametric Eq
Custom Parametric Eq is the final catch all for all equalizer apps that are not compatible with any of the above. With Custom Parametric Eq you can create any parametric or graphic eq configuration you want. You can add as many filters as your app support and for each filter you can configure the adjustable frequency, gain and quality ranges. What you put into these min and max values should match how small and big numbers you can input into your eq app.

**Custom grahpic equalizers** can be created with Custom Parametric Eq by setting both `Min Fc` and `Max Fc` to the frequency of the filter (slider) and setting both `Min Q` and `Max Q` to the quality (width) of the filter.

Knowing the quality of the filters can be quite tricky with graphic equalizers. You can estimate this based on the frequencies of the filters:

1. Calculate frequency differences for the first two filters in octaves: `dFc12 = log2(Fc2 / Fc1)`, or with natural logarithm: `ln(Fc2 / Fc1) / ln(2)`, where `Fc1` is the frequency of the filter number 1 and `Fc2` is the frequency of the filter number 2. This is the bandwidth estimate for the first filter.
2. Calculate the same for filters 2 and 3: `dFc23 = log2(Fc3 / Fc2)`.
3. Calculate average of the two: `(dFc12 + dFc23) / 2`. This is the bandwidth estimate for the second filter.
4. Repeat steps 2 and 3 for each of the parallel filter pairs.
5. Calculate qualities for all of the filters by using [Sengpiel Audio's Q - Bandwidth Calculator](https://sengpielaudio.com/calculator-bandwidth.htm).

Let's see how this works out for a real example. We'll calculate filter qualities for Spotify's built-in equalizer app. The app has filters with frequencies 60, 150, 400, 1000, 2400, 15000.

First the frequency differences in octaves:

* `dFc12 = log2(150 / 60) = 1.32`
* `dFc23 = log2(400 / 150) = 1.42`
* `dFc34 = log2(1000 / 400) = 1.32`
* `dFc45 = log2(2400 / 1000) = 1.26`
* `dFc56 = log2(15000 / 2400) = 2.64`

As we see, most of the gaps are of different size. Makes one think what were the people thinking at Spotify when implementing an equalizer like this...

Next the bandwidths of the filters:

* `BW1 = dFc12 = 1.32`, we'll use the difference of the first two filters for the first filter.
* `BW2 = (dFc23 + dFc12) / 2 = (1.42 + 1.32) / 2 = 1.37`, we'll use the average of the two gaps surrounding the second filter.
* `BW3 = (dFc34 + dFc23) / 2 = (1.32 + 1.42) / 2 = 1.37`
* `BW4 = (dFc45 + dFc34) / 2 = (1.26 + 1.32) / 2 = 1.29`
* `BW5 = (dFc56 + dFc45) / 2 = (2.64 + 1.26) / 2 = 1.95`, we will, however, use value of 1.3 for this since the last filter is so far away from all the others that it's likely that the second to last filter isn't so wide.
* `BW5 = dFc56 = 2.64`

There's of course no guarantees that the actual filter bandwidths are like this, but these are our best estimates.

And finally the qualities with Sengpiel Audio's calculator

* `Q1 = 1.06`
* `Q2 = 1.01`
* `Q3 = 1.01`
* `Q4 = 1.08`
* `Q5 = 1.07`
* `Q6 = 0.48`

Spotify's built-in equalizer allows you to adjust the filter gains between -12dB and +12dB. And with that we have everything we need to create eq optimizer config for Spotify's built-in equalizer:

_Peaking_  
`Min Fc`: 60, `Min Q`: 1.06, `Min gain`: -12  
`Max Fc`: 60, `Min Q`: 1.06, `Min gain`: 12

_Peaking_  
`Min Fc`: 150, `Min Q`: 1.01, `Min gain`: -12  
`Max Fc`: 150, `Min Q`: 1.01, `Min gain`: 12

_Peaking_  
`Min Fc`: 400, `Min Q`: 1.01, `Min gain`: -12  
`Max Fc`: 400, `Min Q`: 1.01, `Min gain`: 12

_Peaking_  
`Min Fc`: 1000, `Min Q`: 1.08, `Min gain`: -12  
`Max Fc`: 1000, `Min Q`: 1.08, `Min gain`: 12

_Peaking_  
`Min Fc`: 2400, `Min Q`: 1.07, `Min gain`: -12  
`Max Fc`: 2400, `Min Q`: 1.07, `Min gain`: 12

_Peaking_  
`Min Fc`: 15000, `Min Q`: 0.48, `Min gain`: -12  
`Max Fc`: 15000, `Min Q`: 0.48, `Min gain`: 12

Easy? Well, no, but this is the last resort that can cover pretty much any possible non-convolution-based equalizer app.