# Vec2f
This class contains the `x` and `y` coordinates.

## Constructors
`Vec2f( void )` - Initialize all components with `0`  
`Vec2f( const float value )` - Initialize all components with `value`  
`Vec2f( const Vec2f& vec2f )` - Copy-constructor for another Vec2f  
`Vec2f( const float x, const float y )` - Initialize components with `x` and `y`  

## Operators
*This operators return a new Vec2f instance*  
`operator +( const float summand ) const` - Addition with single value  
`operator +( const Vec2f& summand ) const` - Addition component-wise  
`operator -( const float subtrahend ) const` - Subtractation by single value  
`operator -( const Vec2f& subtrahend ) const` - Subtraction component-wise  
`operator *( const float factor ) const` - Multiplication with single factor  
`operator *( const Vec2f& factor ) const` - Multiplication component-wise  
`operator /( const float dividend ) const` - Division with single value  
`operator ==( const Vec2f& expr ) const` - Compares for equality  
`operator !=( const Vec2f& expr ) const` - Compares for inequality  
`operator []( unsigned int i ) const` - Access by index of **0** or **1**  

*This operators changes the instance and returning a reference of it*  
`operator +=( const float summand )` - Referenced addition with single value  
`operator +=( const Vec2f& summand )` - Referenced addition component-wise  
`operator -=( const float subtrahend )` - Referenced subtraction by a single value  
`operator -=( const Vec2f& subtrahend )`- Referenced subtraction component-wise  
`operator *=( const float factor )` - Referenced multiplication with single value  
`operator *=( const Vec2f& factor )` - Referenced multiplication component-wise  
`operator /=( const float dividend )` - Referenced division by a single value  
`operator []( unsigned int i )` - Referenced access by an index of **0** or **1**  