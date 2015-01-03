The `-a` / `--auto-correct` option makes RuboCop correct a number of offences automatically. A number of cops already support this feature, but more remain to be implemented.

# Current status

A division of cops into categories based on [revision 372b93b](https://github.com/bbatsov/rubocop/commit/372b93b40a08c86c63be32000fd878fc1ed17dce)
```
commit 372b93b40a08c86c63be32000fd878fc1ed17dce
Author: Bozhidar Batsov <bozhidar@tradeo.com>
Date:   Wed Dec 31 10:08:51 2014 +0200
```

## Planned to support auto-correct and listed in [#743](https://github.com/bbatsov/rubocop/issues/743)

* Lambda

## Should support auto-correct
* CaseIndentation
* CommentAnnotation
* EndOfLine
* EvenOdd
* FavorJoin
* FavorSprintf
* FavorUnlessOverNegatedIf
* FavorUntilOverNegatedWhile
* For
* IfUnlessModifier
* IfWithSemicolon
* LiteralInInterpolation
* Loop
* OneLineConditional
* RaiseArgs
* RedundantException
* RegexpLiteral
* ScopeArgs
* SelfAssignment
* SymbolArray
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

## Already support auto-correct
* AccessModifierIndentation
* ActionFilter
* Alias
* AlignArray
* AlignHash
* AlignParameters
* AndOr
* Attr
* Blocks
* BlockAlignment
* BracesAroundHashParameters
* CharacterLiteral
* CollectionMethods
* ColonMethodCall
* ClassMethods
* DefWithParentheses
* DeprecatedClassMethods
* DotPosition
* EmptyLineBetweenDefs
* EmptyLines
* EmptyLinesAroundAccessModifier
* EmptyLinesAroundBody
* EmptyLiteral
* FinalNewline
* HashMethods
* HashSyntax
* IndentArray
* IndentationConsistency
* IndentationWidth
* IndentHash
* LambdaCall
* LeadingCommentSpace
* MethodCallParentheses
* MethodDefParentheses
* MultilineIfThen
* NilComparison
* NonNilCheck
* Not
* NumericLiterals
* ParenthesesAroundCondition
* PerlBackrefs
* Proc
* RedundantReturn
* RedundantSelf
* Semicolon
* SignalException
* SingleLineMethods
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
* StringConversionInInterpolation
* StringLiterals
* Tab
* TrailingBlankLines
* TrailingComma
* TrailingWhitespace
* VariableInterpolation
* WhenThen
* WhileUntilDo
* WordArray
