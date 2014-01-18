The `-a` / `--auto-correct` option makes RuboCop correct a number of offences automatically. A number of cops already support this feature, but more remain to be implemented.

# Current status

A division of cops into categories based on the revision
```
commit ed842789c1e1e06e51a291d494a1dfd41dca09c9
Merge: 3edb176 343b106
Author: Bozhidar Batsov <bozhidar@batsov.com>
Date:   Thu Jan 16 11:45:48 2014 -0800
```

## Planned to support auto-correct and listed in [#743](https://github.com/bbatsov/rubocop/issues/743)
* AccessModifierIndentation
* BlockAlignment
* EmptyLineBetweenDefs
* IndentationConsistency
* IndentationWidth
* Lambda
* Proc
* WordArray

## Should support auto-correct
* Loop
* CaseIndentation
* ClassMethods
* CommentAnnotation
* DotPosition
* EmptyLinesAroundAccessModifier
* EndOfLine
* EvenOdd
* FavorJoin
* FavorSprintf
* FavorUnlessOverNegatedIf
* FavorUntilOverNegatedWhile
* For
* IfUnlessModifier
* IfWithSemicolon
* MultilineIfThen
* NilComparison
* Not
* OneLineConditional
* RaiseArgs
* RedundantException
* RegexpLiteral
* Semicolon
* SingleLineMethods
* SymbolArray
* Tab
* TrailingComma
* VariableInterpolation
* WhileUntilModifier

## Would affect other files if auto-corrected
* ConstantName
* MethodName
* PredicateName

## Too difficult to get right
* Debugger
* EndAlignment
* ParenthesesAsGroupedExpression
* UnreachableCode
* UselessAssignment
* UselessComparison
* UselessSetterCall

## Impossible
* AsciiComments
* AsciiIdentifiers
* BeginBlock
* BlockNesting
* ClassAndModuleCamelCase
* CaseEquality
* ClassLength
* CyclomaticComplexity
* Documentation
* EndBlock
* Eval
* HandleExceptions
* HasAndBelongsToMany
* LineLength
* LiteralInCondition
* MethodLength
* ParameterLists
* RescueException

## Not yet decided
### Type 'Lint'
* AmbiguousOperator
* AmbiguousRegexpLiteral
* AssignmentInCondition
* ConditionPosition
* ElseLayout
* EmptyEnsure
* EndInMethod
* EnsureReturn
* InvalidCharacterLiteral
* ShadowingOuterLocalVariable
* UselessElseWithoutRescue
* Void

### Type 'Rails' (5)
* DefaultScope
* Output
* ReadAttribute
* Validation

### Type 'Style'
* AccessorMethodName
* BlockComments
* ClassVars
* Encoding
* FlipFlop
* GlobalVars
* MethodCalledOnDoEndBlock
* ModuleFunction
* MultilineBlockChain
* MultilineTernaryOperator
* NestedTernaryOperator
* OpMethod
* RedundantBegin
* RescueModifier
* SingleLineBlockParams
* TrivialAccessors
* UnlessElse
* VariableName

### Already support auto-correct
* Alias
* AlignArray
* AlignHash
* AlignParameters
* AndOr
* Attr
* Blocks
* BracesAroundHashParameters
* CharacterLiteral
* CollectionMethods
* ColonMethodCall
* DefWithParentheses
* EmptyLines
* EmptyLinesAroundBody
* EmptyLiteral
* FinalNewline
* HashMethods
* HashSyntax
* LambdaCall
* LeadingCommentSpace
* MethodCallParentheses
* MethodDefParentheses
* NumericLiterals
* ParenthesesAroundCondition
* PerlBackrefs
* RedundantReturn
* RedundantSelf
* SignalException
* SpaceAfterColon
* SpaceAfterComma
* SpaceAfterControlKeyword
* SpaceAfterMethodName
* SpaceAfterNot
* SpaceAfterSemicolon
* SpaceAroundBlockBraces
* SpaceAroundEqualsInParameterDefault
* SpaceAroundOperators
* SpaceBeforeModifierKeyword
* SpaceInsideBrackets
* SpaceInsideHashLiteralBraces
* SpaceInsideParens
* SpecialGlobalVars
* StringLiterals
* TrailingBlankLines
* TrailingWhitespace
* WhenThen
* WhileUntilDo
