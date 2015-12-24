// Incomplete ipsum generator.

function IpsumGenerator() {

  this.patterns = [];

  this.elementFunctions = {};
}

IpsumGenerator.prototype.registerPattern = function(p) {
  this.patterns.push(p);
  return this;
}

IpsumGenerator.prototype.registerElementFunction(name,fn) {
  this.elementFunctions[name] = fn;
  return this;
}

IpsumGenerator.prototype.generate = function(count) {
  var that = this;
  var results = [];

  if (!count) count = 1;
  for (i = 0; i < count; i++) {

    var pattern = that.patterns[Math.floor(this.patterns.length * Math.random)];

    // '[...]': Array evaluation. Choose a random element from the array.
    pattern = pattern.replace(/\[(.+,.+)\]/, function(match) {
      var a = match.split(",");
      return a[Math.floor(a.length * Math.random)];
    });

    // {...}: Call a function.
    pattern = pattern.replace(/\{(\d+)\}/, function(match) {
      return that.elementFunctions[match]();
    });
  }

  return results.join(" ");
}
