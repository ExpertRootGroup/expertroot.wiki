## Настройка GEANT3
1) В макросе симуляции macro/detector_sim.C :
```
FairRunSim* run = new FairRunSim();
run->SetName("TGeant3");
```
2) В макросе gconfig/SetCuts.C
Установить процессы- 
```
  gMC->SetProcess("PAIR",1); /** pair production*/
  gMC->SetProcess("COMP",1); /**Compton scattering*/
  gMC->SetProcess("PHOT",1); /** photo electric effect */
  gMC->SetProcess("PFIS",0); /**photofission*/
  gMC->SetProcess("DRAY",0); /**delta-ray*/
  gMC->SetProcess("ANNI",1); /**annihilation*/
  gMC->SetProcess("BREM",1); /**bremsstrahlung*/
  gMC->SetProcess("HADR",5); /**hadronic process*/
  gMC->SetProcess("MUNU",1); /**muon nuclear interaction*/
  gMC->SetProcess("DCAY",1); /**decay*/
  gMC->SetProcess("LOSS",2); /**energy loss*/
  gMC->SetProcess("MULS",1); /**multiple scattering*/
```
Установить каты:
```
  Double_t cut1 = 1.0E-6;  //[GeV]
  Double_t cut2 = 1.0E-6;  //[GeV]
  Double_t tofmax = 1.E10; //[ns]

  gMC->SetCut("CUTGAM",cut2);   /** gammas (GeV)*/
  gMC->SetCut("CUTELE",cut2);   /** electrons (GeV)*/
  gMC->SetCut("CUTNEU",cut1);   /** neutral hadrons (GeV)*/
  gMC->SetCut("CUTHAD",cut2);   /** charged hadrons (GeV)*/
  gMC->SetCut("CUTMUO",cut2);   /** muons (GeV)*/
  gMC->SetCut("BCUTE",cut2);    /** electron bremsstrahlung (GeV)*/
  gMC->SetCut("BCUTM",cut2);    /** muon and hadron bremsstrahlung(GeV)*/ 
  gMC->SetCut("DCUTE",cut2);    /** delta-rays by electrons (GeV)*/
  gMC->SetCut("DCUTM",cut2);    /** delta-rays by muons (GeV)*/
  gMC->SetCut("PPCUTM",cut2);   /** direct pair production by muons (GeV)*/
  gMC->SetCut("TOFMAX",tofmax); /**time of flight cut in seconds*/
```

## Настройка GEANT4
1) В макросе симуляции macro/detector_sim.C :
```
FairRunSim* run = new FairRunSim();
run->SetName("TGeant4");
```

2)В макросе gconfig/g4Config.C отследить строку:

```
TG4RunConfiguration* runConfiguration 
             = new TG4RunConfiguration("geomRoot", "QGSP_BERT_HP", "specialCuts");
```
QGSP_BERT_HP - текущий physic list;
specialCuts - использовать VMC каты;

3)В макросе gconfig/SetCuts.C ввести каты как в GEANT3. При такой конфигурации на VMC процессы GEANT не обратит внимание.
 

