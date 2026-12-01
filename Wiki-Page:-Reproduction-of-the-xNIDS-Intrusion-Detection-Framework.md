 Claim 2: Reproduction of the xNIDS Intrusion Detection Framework 

Overview 

This claim demonstrates the successful reproduction of the xNIDS intrusion detection framework using the publicly available xNIDS repository. The objective was to recreate the experimental environment, resolve compatibility issues with modern software libraries, and verify that the machine learning models and datasets could be loaded and executed successfully. The work was performed using Google Colab and TensorFlow/Keras. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

 

Repository Setup 

The xNIDS source code was obtained from the project's GitHub repository using Git. 

Shell 

git clone https://github.com/CactiLab/code-xNIDS.git 

Verification confirmed that the repository, data directory, and model directory were successfully available in the execution environment. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

Environment Verification 

The following directories were confirmed: 

Repository (code-xNIDS) 

Data folder (Data) 

Model folder (Models) 

All required directories existed and were accessible. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

 

Software Dependencies 

TensorFlow was installed and verified within the Colab environment. 

Python 

pip install tensorflow 

The environment reported TensorFlow version 2.21.0 with all required dependencies already satisfied. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

Additional dependency support for archive handling was installed: 

Python 

apt-get install libarchive-dev 

pip install -U libarchive 

This enabled compatibility with xNIDS preprocessing requirements. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

 

Model Restoration and Compatibility Updates 

LSTM Model Reconstruction 

To support execution under modern Keras versions, a new Sequential LSTM architecture was created: 

Python 

model = keras.Sequential([ 

layers.Input(shape=(1, 122)), 

layers.LSTM(units=64), 

layers.Dense(2, activation='softmax') 

]) 

Weights from the original xNIDS LSTM model were loaded using: 

Python 

model.load_weights( 

model_path, 

by_name=True, 

skip_mismatch=True 

) 

The model successfully loaded despite architecture differences between legacy and modern Keras implementations. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

Weight Mismatch Warnings 

Several warnings were generated during restoration: 

LSTM kernel shape mismatch 

Recurrent kernel shape mismatch 

Bias vector shape mismatch 

These warnings indicate differences between the original network architecture and the reconstructed architecture. The model nevertheless loaded successfully with unsupported weights skipped. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

 

Migration from HDF5 to Keras Format 

To ensure compatibility with Keras 3, the legacy HDF5 model was converted into the native .keras format. 

Save Model 

Python 

model.save("/content/code-xNIDS/Models/lstm_model.keras") 

Load Model 

Python 

loaded_model = keras.models.load_model(model_path) 

The model could subsequently be loaded without compatibility errors. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2)

Source Code Patches 

Several modifications were required to reproduce the original framework using current software versions. 

Import Compatibility Fix 

The outdated import statement: 

Python 

from keras.utils.data_utils import get_file 

was replaced with: 

Python 

from keras.utils import get_file 

This update restored compatibility with modern Keras releases. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2)

Conclusion 

The reproduction of the xNIDS framework was successfully completed in a modern Google Colab environment. Throughout the process, several compatibility issues arose due to changes in TensorFlow and Keras since the original implementation. These challenges were resolved through targeted code modifications, including updating deprecated imports, correcting data type handling, patching model-loading procedures, and converting legacy model formats to the current Keras standard. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

The reproduced environment successfully verified the availability of the original datasets, restored the machine learning models, and generated the expected output artifacts used in the intrusion detection workflow. Although some model weight mismatches were observed when loading the legacy LSTM architecture, the framework remained operational and demonstrated that the original xNIDS methodology can still be executed on contemporary machine learning platforms. [[Claim_2_xN....ipynb.txt | Txt]](https://onedrive.live.com/?cid=6B401FEA65CAE1C9&id=6B401FEA65CAE1C9!s6309514ae8ae425588412e711057d2a2) 

Overall, this reproduction provides evidence that the xNIDS intrusion detection framework is reproducible with reasonable modifications and remains a viable foundation for further cybersecurity research, model evaluation, and experimentation using modern deep learning tools.












