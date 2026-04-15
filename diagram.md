```mermaid
classDiagram

class Classifier {
    <<abstract>>
    *train()*
    *predict()*
}

class AnotherClassifier {
    +train()
    +predict()
}

class KNNClassifier {
    +train()
    +predict()
}

class NNClassifier {
    +train()
    +predict()
}

class DataPoint {
    -double x
    -double y
    -double z
    -int label
    +getX()
    +getY()
    +getZ()
    +getLabel()
}

class FileHandler {
    +loadLabeledData(filename)
    +loadUnknownData(filename)
}

Classifier <|-- AnotherClassifier
Classifier <|-- KNNClassifier
Classifier <|-- NNClassifier
```