# Umasuthan: detector

Folder: `detector`. Python with scikit-learn, XGBoost and PyTorch.

- [ ] **Week 1.** Download [USBVPN2022](https://zenodo.org/records/7301756) and the 1.05 GB [VNAT](https://www.ll.mit.edu/r-d/datasets/vpnnonvpn-network-application-traffic-dataset-vnat) file into `data/`, which git ignores
- [ ] **Week 1.** Write down each dataset's fields, and check that packet size means payload size in USBVPN2022
- [ ] **Week 1.** Agree the feature columns with Pranesh
- [ ] **Week 2.** Load USBVPN2022 and hold out a test set. Leave out IP addresses, ports and dates
- [ ] **Week 3.** Train Random Forest and XGBoost for VPN or not. The paper reports 99.9%. **Gate 1**
- [ ] **Week 4.** Add the MLP, then protocol type. The paper reports 94.0%
- [ ] **Week 4.** Put our scores beside the paper's in `results`
- [ ] **Week 5.** Test on VNAT, for VPN or not only, because its VPN traffic is all OpenVPN. Never train on it
- [ ] **Week 6.** Fix what VNAT shows, then freeze the detector. **Gate 2**
- [ ] **Week 7.** Check the labels and class balance of our own captures
- [ ] **Week 8.** Test on all our captures. Keep SoftEther as test only. **Gate 3**
- [ ] **Weeks 9 to 11.** Each round: test the old model on the new captures, retrain with some of them, then test on separate sessions. Give Srinath the scores
- [ ] **Week 12.** Final detection tables; write the report section on the detector
- [ ] **Week 13.** Write the limitations section

Report precision, recall, F1 and ROC-AUC every time. Accuracy alone misleads, because 85% of USBVPN2022 flows are not VPN.

**Be ready to explain in the viva:** why the test data is kept apart, why we retrain every round, and which features matter most.
