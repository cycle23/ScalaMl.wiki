Execution of portions of the tests in order to hone in on results can be done directly from the console,

ie:

```
~/learn/ScalaML> sbt console
...
scala >
```

From here, you can execute imports from, say, LogBinRegressionEval.scala, with the exception of the *.app.Eval portion (I fiddled with the original source file to extract these parts):

```
scala> :paste
// Entering paste mode (ctrl-D to finish)

import java.awt.Color
import scala.util.{Try, Success, Failure}
import scala.io.Source
import org.apache.log4j.Logger
import org.scalaml.plots._
import org.scalaml.stats.{Stats, MinMaxVector}
import org.scalaml.trading.{Signal, YahooFinancials}
import org.scalaml.core.Types
import org.scalaml.core.Types.ScalaMl._
import org.scalaml.supervised.regression.logistic.LogBinRegression
import org.scalaml.util.{DisplayUtils,  LoggingUtils}
import LoggingUtils._, YahooFinancials._
import org.scalaml.stats.XTSeries._

val name: String = "LogBinRegressionEval"
val NITERS = 4000
val EPS = 5e-4
val ETA = 0.005
val path_training = "resources/data/Chap1/CSCO.csv"
val path_test = "resources/data/Chap1/CSCO2.csv"
type Labels = (XVSeries[Double], XSeries[Double])
val volatilityI = 0
val volumeI = 1


def extract(cols: Iterator[Array[String]]): Try[Labels] = Try {
val features = Array[YahooFinancials](LOW, HIGH, VOLUME, OPEN, ADJ_CLOSE)
val low = 0; val high = 1; val volume = 2; val open = 3; val adj_close = 4
val conversion = toDblArray(features)
val featureVals = cols.map( conversion(_)).toVector
val maxVolatility: Double = 1.0
val ratioFactor: Double = 1.0
val XVandXSeriesPairs =
featureVals.map(x =>
(Array[Double](maxVolatility - x(low)/x(high), x(volume)),x(adj_close)/x(open)- ratioFactor))
XVandXSeriesPairs.unzip
}

def display(volatilityVolume: Vector[DblPair]): Unit = {
if( DisplayUtils.isChart ) {
val info = Legend(
"LogBinRegressionEval", 
"LogBinRegression: CSCO 2012-13: Model features",
"Normalized session volatility",
"Normalized session Volume"
)
ScatterPlot.display(volatilityVolume, info, new BlackPlotTheme)
}
}

def displayLabel(price: XSeries[Double]): Unit = {
if( DisplayUtils.isChart ) {
val info = Legend("LogBinRegressionEval", 
"CSCO 2012-13: Training label",
"Trading sessions",
"Normalized stock price variation")
LinePlot.display(price, info, new BlackPlotTheme)
}
}

def toString2(testValue: DblArray, normValue: DblArray, res: (Int, Double)): String = 
s"input ${testValue.mkString(",")} normalized ${normValue.mkString(",")} class $res"

def logRegr(labels: Labels): Try[LogBinRegression] = Try {
display(labels._1.map( x => (x(0), x(1))))
val normLabels = normalize(labels._2).get
new LogBinRegression(labels._1, normLabels, NITERS, ETA, EPS)  
}


def load(fileName: String): Try[Labels] =  {
val src =  Source.fromFile(fileName)
val lines = src.getLines
val fields = lines.map(_.split(","))
val cols = fields.drop(1)
val data = extract(cols)
src.close
data
}

// Exiting paste mode, now interpreting.

import java.awt.Color
import scala.util.{Try, Success, Failure}
import scala.io.Source
import org.apache.log4j.Logger
import org.scalaml.plots._
import org.scalaml.stats.{Stats, MinMaxVector}
import org.scalaml.trading.{Signal, YahooFinancials}
import org.scalaml.core.Types
import org.scalaml.core.Types.ScalaMl._
import org.scalaml.supervised.regression.logistic.LogBinRegression
import org.scalaml.util.{DisplayUtils, LoggingUtils}
import LoggingUtils._
import YahooFinancials._
import org.scalaml.stats.XTSeries._
name: String = LogBinRegressionEval
NITERS: Int = 4000
EPS: Double = 5.0E-4
ETA: Double = 0.005
path_training: String = resources/data/Chap1/CSCO.csv
path_test: String = resources/data/Chap1/CSCO2.csv
defined type alias Labels
volatilityI: Int = 0
volumeI: Int = 1
extract: (cols...
scala> :paste
// Entering paste mode (ctrl-D to finish)

for {
(volatilityVolume, priceRatio) <- load(path_training)
minMaxVec <- Try(new MinMaxVector(volatilityVolume))
normVolatilityVol <- Try(minMaxVec.normalize(0.0, 1.0))
classifier <- logRegr(normVolatilityVol, priceRatio)
(testVolatilityVolume, testPriceRatio) <- load(path_test)
normTestValueVolatility <- minMaxVec.normalize(testVolatilityVolume(volatilityI))
classVolatility <- classifier.classify(normTestValueVolatility)
normTestValueVolume <- minMaxVec.normalize(testVolatilityVolume(volumeI))
classVolume <- classifier.classify(normTestValueVolume)
} 
yield {
val stockPrice = normalize(priceRatio)
displayLabel(stockPrice.get)
val modelStr = classifier.model.toString
val result = (s"""${toString2(testVolatilityVolume(volatilityI),normTestValueVolatility,classVolatility)}|\n${toString2(testVolatilityVolume(volumeI),normTestValueVolume,classVolume)}""").stripMargin
Console.println(s"$modelStr\n$result")
}

// Exiting paste mode, now interpreting.

warning: there were two inliner warnings; re-run with -Yinline-warnings for details
weights: -0.03286129128218697,-0.5677488508393134,-1.016382273493835
input 0.008837209302325677,4.10914E7 normalized 0.06306471253904308,0.06147527493891754 class (0,0.46725976682549425)|
input 0.06949806949806936,3.618657E8 normalized 0.5171000761944574,0.6415991941274024 class (0,0.273178733741151)
res13: scala.util.Try[Unit] = Success(())
```

And the resultant plots are easily examined from here.

It'd probably be easier to convert these to little standalone applications, or just to inject some timers or keyboard waits into the test routines, which would then timeout with failures only if it took >50s. 

But it is also likely to be useful to create some helper classes for more long term REPL experiments.