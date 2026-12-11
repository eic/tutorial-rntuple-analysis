---
title: "Analyzing the Reconstruction Output"
teaching: 20
exercises: 40
---

::::::::::::::::::::::::::::::::::::::::::::: questions

- How does one utilize the reconstruction output RNTuple to do an analysis?

:::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::: objectives

- Become familiar with analysing RNTuples using PODIO.
- Understand how to access truth/particle information.
- Find track efficiency and resolution.

:::::::::::::::::::::::::::::::::::::::::::::

So far, we have only looked at (and plotted) some information from our file interactively. This is very useful and can help us identify the variables we want to deal with. However, we can't really use these techniques to conduct a full analysis of the data. To do so, we typically use a script or macro. In this part of the tutorial, we will create a script that we can use to do a relatively straightforward analysis of our file.

## Reading the Output RNTuple

The simulation output RNTuples are "flat" in the sense that there is no event class structure embedded within the RNTuple and no additional libraries are needed to handle the output. Therefore, the end user can simply read the values stored in each collection using whatever method/workflow they are most comfortable with. In this tutorial, we will explore an approach using PODIO (Plain Old Data I/O). This uses the flat data structure directly.

<!---

## Sample Analysis with ROOT TTreeReader: Track Efficiency and Resolution

As a sample exercise to become familiar with the simulation output and how to use it in a realistic setting, we will find the tracking eficiency and resolution. We will need to access the reconstructed track information and the truth particle information and we will have to associate the individual tracks and particles to one another. 

Before we begin, we should create a skeleton macro to handle file I/O. For the `TTreeReader` example, we will use a simple ROOT macro. Using your favorite text editor, create a file with a name like `trackAnalysis.C` or something similar and copy in the following code: 

```c++
void trackAnalysis(TString infile="path_to_your_simu_file")
  {
    // Set output file for the histograms
    TFile *ofile = TFile::Open("out.hist.root","RECREATE");

    // Analysis code will go here

    ofile->Write(); // Write histograms to file
    ofile->Close(); // Close output file
  }
```

We will need momentum, generator status, and particle species information for the truth particles and momentum information for the reconstructed tracks. The reconstructed track information can be accessed from two different branches: CentralCKFTrackParameters and ReconstructedChargedParticles. We can access these branches using a TTreeReaderArray.

::::::::::::::::::::::::::::::::::::::::::::: callout

ROOT TTreeReaderArrays:

TTreeReader and the associated TTreeReaderArray is a simple interface for reading data from a TTree. The class description and examples can be seen in [the ROOT TTreeReader class documentation](https://root.cern/doc/v630/classTTreeReader.html). To instantiate the reader and access values from a given branch (e.g. the MCParticles branch), one would use the following calls:

```c++
// Set up input file chain
TChain *mychain = new TChain("events");
mychain->Add(infile);

// Initialize reader
TTreeReader tree_reader(mychain);

// Access whatever data-members you need
TTreeReaderArray<int> partGenStat(tree_reader, "MCParticles.generatorStatus");
TTreeReaderArray<float> partMomX(tree_reader, "MCParticles.momentum.x");
...
```

The branches and their members can be viewed by opening a file with TBrowser (`new TBrowser()`) from within ROOT. Once you have defined the `TTreeReaderArray` objects for the data-members you want to look at, you can loop over the events and the members within that event:

```c++
while(tree_reader.Next()) { // Loop over events
 for(unsigned int i=0; i<partGenStat.GetSize(); i++) // Loop through particles in the event
   {
     int particleStatus = partGenStat[i]; // Access data-members as you would an array
     float particleXMomentum = partMomX[i]; // partMomX should have same number of entries as partGenStat because they are in the same branch
     ...
   }
}
```

All members of the same branch should have the same number of entries, so it is sufficient to use any member of the branch to set the limit of your loop.

:::::::::::::::::::::::::::::::::::::::::::::

We will proceed using the ReconstructedChargedParticles branch as this will give us a chance to practice using links, copy the following lines into your analysis macro.

```c++
// Set up input file chain
TChain *mychain = new TChain("events");
mychain->Add(infile);

// Initialize reader
TTreeReader tree_reader(mychain);

// Get Particle Information
TTreeReaderArray<int> partGenStat(tree_reader, "MCParticles.generatorStatus");
TTreeReaderArray<double> partMomX(tree_reader, "MCParticles.momentum.x");
TTreeReaderArray<double> partMomY(tree_reader, "MCParticles.momentum.y");
TTreeReaderArray<double> partMomZ(tree_reader, "MCParticles.momentum.z");
TTreeReaderArray<int> partPdg(tree_reader, "MCParticles.PDG");

// Get Reconstructed Track Information
TTreeReaderArray<float> trackMomX(tree_reader, "ReconstructedChargedParticles.momentum.x");
TTreeReaderArray<float> trackMomY(tree_reader, "ReconstructedChargedParticles.momentum.y");
TTreeReaderArray<float> trackMomZ(tree_reader, "ReconstructedChargedParticles.momentum.z");

// Get Links Between MCParticles and ReconstructedChargedParticles
TTreeReaderArray<int> recoAssoc(tree_reader, "_ReconstructedChargedParticleLinks_from.index");
TTreeReaderArray<int> simuAssoc(tree_reader, "_ReconstructedChargedParticleLinks_to.index");
```

The last two lines encode the link between a ReconstructedChargedParticle and an MCParticle where the matching is determined by the EICrecon [reconstruction algorithms](https://github.com/eic/EICrecon/tree/main/src/algorithms/reco) which generate the ReconstructedChargedParticle objects.

::::::::::::::::::::::::::::::::::::::::::::: callout

Compiling ROOT Macros:

- If you are analysing a large number of events, you may wish to compile your macro to increase throughput. An example of how you can create and compile a root macro is included in the [Exercise Scripts section](../learners/exercise-scripts.md#compiled-root-scripts).

:::::::::::::::::::::::::::::::::::::::::::::

### Efficiency Analysis

::::::::::::::::::::::::::::::::::::::::::::: callout

Hint:
Refer to [the script template](../learners/exercise-scripts.md#efficiencyanalysisc) if you're having trouble putting things in the right place.

:::::::::::::::::::::::::::::::::::::::::::::

Now that we have access to the data we need we will begin constructing our efficiency plots, starting with efficiency as a function of the true particle pseudorapidity. The basic strategy is outlined below:

1. Loop over all events in the file
2. Within each event, loop over all stable charged particles
3. Identify the ReconstructedChargedParticle (if any) linked to the truth particle we are looking at
4. Create and fill the necessary histograms

Here is the code to implement these steps:

```c++
// Define Histograms
TH1D *partEta = new TH1D("partEta","Eta of Thrown Charged Particles;Eta",100,-5.,5.);
TH1D *matchedPartEta = new TH1D("matchedPartEta","Eta of Thrown Charged Particles That Have Matching Track",100,-5.,5.);

TH1D *matchedPartTrackDeltaR = new TH1D("matchedPartTrackDeltaR","Delta R Between Matching Thrown and Reconstructed Charged Particle",5000,0.,5.);

while(tree_reader.Next()) { // Loop over events

  for(unsigned int i=0; i<partGenStat.GetSize(); i++) // Loop over thrown particles
    {
	    if(partGenStat[i] == 1) // Select stable thrown particles
	      {
	        int pdg = TMath::Abs(partPdg[i]);

	        if(pdg == 11 || pdg == 13 || pdg == 211 || pdg == 321 || pdg == 2212) // Look at charged particles (electrons, muons, pions, kaons, protons)
	          {
		          TVector3 trueMom(partMomX[i],partMomY[i],partMomZ[i]);

		          float trueEta = trueMom.PseudoRapidity();
		          float truePhi = trueMom.Phi();
	    
		          partEta->Fill(trueEta);

              // Loop over links to find matching ReconstructedChargedParticle
		          for(unsigned int j=0; j<simuAssoc.GetSize(); j++)
		            {
		              if(simuAssoc[j] == i) // Find link index matching the index of the thrown particle we are looking at
		                {
			                TVector3 recMom(trackMomX[recoAssoc[j]],trackMomY[recoAssoc[j]],trackMomZ[recoAssoc[j]]); // recoAssoc[j] is the index of the matched ReconstructedChargedParticle

                      // Check the distance between the thrown and reconstructed particle
			                float deltaEta = trueEta - recMom.PseudoRapidity();
			                float deltaPhi = TVector2::Phi_mpi_pi(truePhi - recMom.Phi());
			                float deltaR = TMath::Sqrt(deltaEta*deltaEta + deltaPhi*deltaPhi);

			                matchedPartTrackDeltaR->Fill(deltaR);

			                matchedPartEta->Fill(trueEta); // Plot the thrown eta if a matched ReconstructedChargedParticle was found
                    }
                }
            }            
        }
    }
}
```

We should now have everything we need to find the track efficiency as a function of pseudorapidity. To run the macro and produce an output file containing the histograms we defined, simply type `root -l -q trackAnalysis.C`. After the macro runs, you can open the root file to inspect the histograms. The efficiency can be found by taking the ratio of matchedPartEta over partEta.

::::::::::::::::::::::::::::::::::::::::::::: callout

Question:

- Do the histogram ranges make sense?
- We plot the distance between thrown and reconstructed charged partices, does this distribution look reasonable?
- When filling the matchedPartEta histogram (the numerator in our efficiency), why do we use again the true thrown eta instead of the linked reconstructed eta?

:::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::: challenge

## Exercise

For all **scattered electrons**, **charged pions** and **protons** in our events:

- Find the efficiency as a function of particle momentum. Are there cuts on any other quantities you should place to get a sensible result?
- Find the efficiency for some 2-D correlations: momentum vs eta; phi vs eta
- Plot some kinematic distributions (momentum, eta, etc) for all ReconstructedChargedParticles, not just those that are linked to a thrown particle

:::::::::::::::  solution

Build the efficiency exactly as for eta, but fill numerator/denominator histograms in the relevant
kinematic variable and divide at the end. Select each species by its PDG code (11, 211, 2212) and
require `generatorStatus == 1`. A momentum acceptance cut is usually needed to avoid dividing by
near-empty bins at very low momentum. For the 2-D correlations, fill 2-D histograms of the thrown
quantity (denominator) and the matched-thrown quantity (numerator) and divide. See the
[efficiency script template](../learners/exercise-scripts.md#efficiencyanalysisc) for a worked
version.

:::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::

### Resolution Analysis

::::::::::::::::::::::::::::::::::::::::::::: callout

Hint:
Refer to [the script template](../learners/exercise-scripts.md#resolutionanalysisc) if you're having trouble putting things in the right place.

:::::::::::::::::::::::::::::::::::::::::::::

Next, we will look at track momentum resolution, that is, how well the momentum of the reconstructed track matches that of the thrown particle. We should have all of the "infrastructure" we need in place to do the analysis, we just need to define the appropriate quantities and make the histograms. It only makes sense to define the resolution for tracks and particles which are linked with one another, so we will work within the loop over links. Define the resolution expression and fill a simple histogram:

```c++
TH1D *trackMomentumRes = new TH1D("trackMomentumRes","Track Momentum Resolution",2000,-10.,10.);
...
// Loop over links to find matching ReconstructedChargedParticle
for(unsigned int j=0; j<simuAssoc.GetSize(); j++)
  {
    if(simuAssoc[j] == i) // Find link index matching the index of the thrown particle we are looking at
      {
        ...
        double momRes = (recMom.Mag() - trueMom.Mag())/trueMom.Mag();

        trackMomentumRes->Fill(momRes);
      }
  }  
```

While this plot will give us a sense of what the tracking resolution is, we don't expect the resolution to be constant for all momenta or eta. We can get a more complete picture by plotting the resolution as a function of different kinematic quantities. 

::::::::::::::::::::::::::::::::::::::::::::: challenge

## Exercise

For all **scattered electrons**, **charged pions** and **protons** in our events:

- Make 2-D plots of resolution vs true momentum and vs true pseudorapidity.

:::::::::::::::  solution

Inside the link loop, compute `momRes = (recMom.Mag() - trueMom.Mag())/trueMom.Mag()` and
fill a 2-D histogram with the true momentum (or true pseudorapidity) on one axis and `momRes` on the
other, once per matched particle of the chosen species. Profiling these 2-D histograms (or taking
the width of `momRes` in slices) gives the resolution as a function of the kinematic variable. See
the [resolution script template](../learners/exercise-scripts.md#resolutionanalysisc).

:::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::: callout

Question:

- Will the histogram ranges for each particle species be the same?
- Could we present the resolution values in a more understandable way?

:::::::::::::::::::::::::::::::::::::::::::::

-->

::::::::::::::::::::::::::::::::::::::::::::: keypoints

- Flat tree structure provides flexibility in analysis.
- The ReconstructedChargedParticles collection holds information on reconstructed tracks.

:::::::::::::::::::::::::::::::::::::::::::::
