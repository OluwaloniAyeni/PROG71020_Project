```mermaid
classDiagram

class Classifier {
    <<abstract>>
    *predict()*
}

class AnotherClassifier {
    +predict()
}

class KNNClassifier {
    +predict()
}

class NNClassifier {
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
