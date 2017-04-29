## tensorflow, tensorflow-gpu 성능테스트
 - Windows 10 
 - CPU : i3-3225
 - GPU : 이엠텍 gtx 1080 super jet 
 - python : Anaconda3-4.2.0-Windows-x86_64
 - https://www.tensorflow.org/install/install_windows

### https://github.com/aymericdamien/TensorFlow-Examples
 - 3_NeuralNetworks/autoencoder.py
   * cpu only : 2 m 21 s
   * gpu : 1 m 27 s
 - 3_NeuralNetworks/bidirectional_rnn.py ( Iter 99840 )
   * cpu only : 1 m 14 s
   * gpu : 0 m 55 s
 - **3_NeuralNetworks/convolutional_network.py** ( Iter 199680 )
   * **cpu only : 14 m 17 s**
   * **gpu : 1 m 12 s**
 - 3_NeuralNetworks/dynamic_rnn.py ( Iter 999680 )
   * cpu only : 6 m 10 s, 6 m 14 s
   * gpu : 3 m 23 s
 - 3_NeuralNetworks/multilayer_perceptron.py
   * cpu only : 1 m 6 s
   * gpu : 1 m 9 s
 - 3_NeuralNetworks/recurrent_network.py
   * cpu only : 1 m 10 s
   * gpu : 0 m 54 s
   
